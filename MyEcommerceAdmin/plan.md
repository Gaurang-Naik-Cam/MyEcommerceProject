# Migration Plan: MyEcommerce (MVC 5 / .NET Framework 4.8) -> modern .NET + Web API

Status: **plan only, no migration work started.** Tick the boxes as you go.

## 1. Goal and context

Convert the single ASP.NET MVC 5 / EF6 project `MyEcommerceAdmin` (customer storefront + admin back office) into a **.NET (latest LTS) Web API** that any web or mobile client can consume, keeping all current features: catalog, search and filters, cart, wishlist, checkout (cash on delivery), profile, admin CRUD, orders, dashboard, reports.

Why a straight port is not enough (verified by reading all 19 controllers):
- **Cart and user are static fields** (`Models/TempShpData`: `UserID`, `items`; `Models/TemData`: `EmpID`). Every visitor shares one cart and one "current user".
- **No `[Authorize]` anywhere.** All admin URLs are open. No ownership checks (wishlist remove, account update, order details).
- **Plaintext passwords** (customers and admins), compared directly, shown in edit forms and in the Customers report.
- **Checkout is unsafe:** `Max()+1` IDs, five or more `SaveChanges` with no transaction, totals and discount trusted from the client form, no stock decrement.
- **Entities bound directly** in Register/Update/Category/SubCategory/Supplier (over-posting), state-changing GETs (add to cart, remove, place order).
- **Crystal Reports** (`Reports/*.rpt`) has no .NET Core runtime; `ReportsController` has its own hard-coded connection string.
- HTML-fragment responses (`_Success` / `_Error` partials, ViewBag) must become JSON with status codes.

## 2. Assumptions (change before starting if wrong)

1. Target **.NET 10 (LTS)**; check at start whether a newer release is preferred (`dotnet --list-sdks`).
2. **API only.** Razor views are not ported; they are a reference for payloads. A new web/mobile UI is a separate project. (If the Razor UI must survive, add an optional Phase 10.)
3. Auth: **JWT bearer + ASP.NET Core Identity**, roles `Admin`, `Customer`.
4. DB: **EF Core on the existing SQL Server database** (`R49_MyEcommerceDB`), adopted with a baseline migration, then incremental migrations.
5. Reports: JSON data endpoints + PDF export with **QuestPDF**.
6. Legacy project stays untouched and runnable until the API is signed off.

## 3. Target solution layout

```
MyEcommerce.sln
  src/MyEcommerce.Domain          entities, enums
  src/MyEcommerce.Infrastructure  EF Core DbContext + configurations + migrations, Identity, file storage, PDF reports
  src/MyEcommerce.Application     services, DTOs, validators
  src/MyEcommerce.Api             controllers, auth, middleware, Swagger
  tests/MyEcommerce.Tests         unit + integration tests
  MyEcommerceAdmin (legacy)       reference only
```
Keep it to these projects. No generic repository on top of EF Core.

## 4. Step-by-step plan

### Phase 0: Safety net and setup
- [ ] `git init` at the solution root (no repo exists), add `.gitignore` (`bin/`, `obj/`, `.vs/`, `packages/`), commit the current state.
- [ ] Restore `R49_MyEcommerceDB.bak` to a local SQL Server; confirm the legacy app runs. This is the behavioural baseline.
- [ ] Install target .NET SDK; create the solution and the four `src` projects plus the test project.
- [ ] Create `appsettings.json` / user-secrets for the connection string (no hard-coded strings).

### Phase 1: Domain and data (EF6 -> EF Core)
- [ ] Copy the 18 entities from `Models/` into Domain: Category, SubCategory, Product, Supplier, Customer, Order, OrderDetail, Payment, PaymentType, ShippingDetail, Review, RecentlyView, Wishlist, Role, admin_Employee, admin_Login, genMainSlider, genPromoRight. Do **not** copy `TempShpData`, `TemData`, `*VM` classes, `TopSoldProduct` (replaced by DTOs).
- [ ] Run `dotnet ef dbcontext scaffold` against the restored DB as the **source of truth**, then hand-tune into `AppDbContext` with one `IEntityTypeConfiguration<T>` per entity. Specific known differences:
  - **Shadow FK columns:** the EF6 migration created `admin_Login.Role_RoleID` and `Payments.PaymentType_PayTypeID` in addition to `RoleType` and `Payment.Type`. Decide per column: map the real FK or drop the extra column in a later migration.
  - **Cascade delete:** EF6 cascaded Product->Category/Supplier, OrderDetail->Order/Product, Order->Customer, Wishlist/RecentlyView->Customer/Product, SubCategory->Category, genPromoRight->Category, admin_Login->admin_Employee. Reproduce what the DB actually has; consider switching Product/OrderDetail/Order relations to **restrict + soft delete** so history is not lost.
  - **Decimal precision:** set explicitly (`HasPrecision(18,2)`).
  - **Strings are `nvarchar(max)`** today (no lengths). Add sensible `MaxLength` values in a later migration, not the baseline.
  - **Money types are inconsistent:** `Order.Discount/Taxes/TotalAmount` are `int?`, `OrderDetail` amounts are `decimal?`. Move orders to `decimal` in a migration.
  - **Lazy loading:** EF6 `virtual` navigations are used implicitly in views (e.g. `item.Product.PicturePath`). In EF Core use explicit `Include()`/projections; do not enable lazy-loading proxies.
  - **Odd names:** `Review.Review1`, `Review.DateTime`; rename in DTOs, keep the column names via `HasColumnName`.
- [ ] **Baseline migration with empty `Up()`** so the existing DB is adopted (EF6 history table `__MigrationHistory` is ignored). Never run it against a populated DB without a backup.
- [ ] Add migration 2 for: Identity tables, refresh tokens, `Order.Status` (+ timestamps; today there are no status columns, the dashboard counters are commented out), `Cart` / `CartItem`, soft-delete flag where chosen.
- [ ] Make the ID columns real identity columns (they are `[Key]` ints, so identity already). Delete all `Max()+1` logic.

### Phase 2: Authentication and authorization
- [ ] Add Identity with `AppUser` linked to `Customer` and `admin_Employee`; roles `Admin`, `Customer` (map existing `Role` table to Identity roles).
- [ ] **Password migration:** on a copy of the DB, read plaintext passwords from `Customers` and `admin_Login`, create Identity users with hashed passwords, verify login for a sample, then blank/drop the plaintext columns. Irreversible, so back up first.
- [ ] Endpoints: `POST /api/v1/auth/register`, `/login`, `/refresh`, `/logout`. Admin logs in through the same endpoint (role claim).
- [ ] JWT config (issuer, audience, signing key from secrets, short access token, refresh token). Policies `AdminOnly`, `CustomerOnly`; default policy = authenticated; `[AllowAnonymous]` only on catalog/home/auth.
- [ ] Read identity from claims everywhere. Remove `TempShpData.UserID`, `TemData.EmpID`, `Session["username"]`.
- [ ] Resource-level checks: a customer may only read/update their own profile, cart, wishlist, orders, reviews.
- [ ] Enforce unique usernames/emails (legacy `Login` throws on duplicates via `SingleOrDefault`).

### Phase 3: Application services (move logic out of controllers)
Use DTOs (never entities), FluentValidation or data annotations, async EF with `CancellationToken`, `AsNoTracking` for reads, DI-scoped `DbContext` (no static contexts like the one in `LoadDataController`).

- [ ] **CatalogService:** list with server-side paging, `q` search, category/subcategory, price range, sort. Fix legacy behaviour: search and filters ran **in memory after `ToList()`**; use SQL-side `Contains/StartsWith`. Product details with reviews, average rating (legacy used integer division, so ratings were truncated; use decimal), related products (exclude the product itself), recently viewed / top-by-price fallback. Autocomplete (`GET products/suggest?term=`), replacing `Product1/GetProducts`.
- [ ] **CartService:** per-user DB cart. Add (merge quantity instead of duplicate lines), update quantity (validate >= 1), remove. Price re-read from the product, not a stale snapshot.
- [ ] **CheckoutService:** single transaction creating ShippingDetail, Payment, Order, OrderDetails. **Recompute totals and discount server-side**; ignore client `totalAmount`/`discount`. Validate payment type (COD only), cart not empty, quantity vs `UnitInStock`. Decrement stock (new behaviour; legacy never did). Clear cart on success. Set order status.
- [ ] **OrderService:** customer order history (missing today), admin list and details. Details must use the order's **stored** totals (legacy `Order/Details` recomputed with a hard-coded discount of 0, so it could disagree with what was charged), plus status update.
- [ ] **Wishlist, Review, Profile services.** Wishlist: no duplicates, ownership checks, "move to cart". Review: rating range 1-5, one per customer/product (decision), no crash on anonymous users.
- [ ] **Admin services:** product, category, subcategory, supplier, customer, employee CRUD (legacy had only Create for Category/SubCategory; add Edit/Delete). Dependency-aware delete (legacy hard-deleted referenced rows). Dashboard stats (latest 10 orders, counts by status, sales series for charts).
- [ ] **Do not port the broken legacy actions as-is:** the `Details`/`Info` POSTs that mark `Unchanged` (save nothing), the Create-error paths populating the wrong dropdown, `AddReview` redirect, `Supplier.Edit` dead null check, hard-coded `Discount = 0` in `GetDefaultData`. Record each as "dropped" or "fixed" in the PR.

### Phase 4: API controllers (legacy action -> endpoint)
Conventions: `[ApiController]`, `api/v1/...`, DTO in/out, `ProblemDetails` for errors, correct status codes (200/201/204/400/401/403/404/409), pagination envelope `{ items, page, pageSize, total }`. Use POST/PUT/PATCH/DELETE for every state change (no more state-changing GETs).

| Legacy | New endpoints | Access |
|---|---|---|
| Account, Profile | `POST auth/register`, `POST auth/login`, `GET/PUT me`, `PUT me/password` | public / customer |
| Home | `GET home` (slider, promos, featured and top-sold lists). Legacy hard-codes four category names ("Men's Fashion", ...); drive this by config or a `featured` flag | public |
| Product1 | `GET products` (q, categoryId, subCategoryId, minPrice, maxPrice, page, pageSize, sort), `GET products/{id}`, `GET products/suggest`, `GET products/{id}/reviews`, `POST products/{id}/reviews` | public / customer |
| MyCart | `GET cart`, `POST cart/items`, `PUT cart/items/{id}`, `DELETE cart/items/{id}` | customer |
| WishList | `GET wishlist`, `POST wishlist`, `DELETE wishlist/{id}`, `POST wishlist/{id}/move-to-cart` | customer |
| CheckOut, ThankYou | `GET checkout/payment-methods`, `POST checkout`, `GET orders`, `GET orders/{id}` | customer |
| admin_Login | merged into `auth/login` | public |
| Dashboard | `GET admin/dashboard` | admin |
| Product | `GET/POST/PUT/DELETE admin/products`, `POST admin/products/{id}/image` | admin |
| Category, SubCategory, Supplier | full CRUD under `admin/...` | admin |
| Customer, Employee | CRUD under `admin/customers`, `admin/employees` (never return password hashes) | admin |
| Order | `GET admin/orders`, `GET admin/orders/{id}`, `PUT admin/orders/{id}/status` | admin |
| Reports | `GET admin/reports/stock\|customers\|sales` (JSON) and `.../pdf` | admin |
| LoadData (static helper) | removed; cart count/totals and wishlist count come in cart/home DTOs | n/a |

### Phase 5: Files and images
Legacy: Product, Customer, Employee and Account register save to `~/Images/{guid}.ext` with `SaveAs(Server.MapPath(...))`; DB stores the `~/Images/...` string; no type/size validation; old files orphan on replace; delete uses a stored virtual path (path-tampering risk).
- [ ] `IFileStorage` (local `wwwroot/images` now, blob later); `IFormFile`, allowlist of extensions and content types, size limit, server-generated names only.
- [ ] Return **absolute image URLs** in DTOs. Normalise existing `~/Images/x.jpg` values to `/images/x.jpg` (one-off SQL update) and move the ~70 existing files, keep `noimage.jpg`. `genMainSlider.ImageURL`/`genPromoRight.ImageURL` are used directly as `src`, so check them too.
- [ ] Delete the old file when an image is replaced or the entity deleted; never trust a client-supplied path.

### Phase 6: Reports
- [ ] Rebuild the three queries as EF projections with **explicit columns** (legacy is `SELECT *`, and joined tables share names like `Name`, `CategoryID`, `Discount`, `TotalAmount`):
  - Stocks: Products + Categories + Suppliers
  - Customers: Customers (**exclude passwords**)
  - Sales: OrderDetails + Orders + Products
- [ ] The `.rpt` files are binary and their exact columns were **not** confirmed; open them in the Crystal designer (or compare against the PDFs from the legacy app) to get headers, grouping and totals.
- [ ] Generate PDFs with QuestPDF behind `.../pdf`; return real HTTP errors, not HTML with `ex.Message` (legacy leaks it).
- [ ] Remove all `CrystalDecisions` references.

### Phase 7: Cross-cutting
- [ ] Swagger/OpenAPI with Bearer auth, API versioning (`Asp.Versioning`).
- [ ] CORS limited to known web/mobile origins.
- [ ] Global exception handler to `ProblemDetails`; Serilog; health checks.
- [ ] Rate limiting on auth endpoints; HTTPS redirect + HSTS.
- [ ] Config via `appsettings.{Env}.json` and secrets; remove both hard-coded connection strings.
- [ ] Replace `PagedList` with `Skip/Take` + total count; use `System.Text.Json`.
- [ ] Dropped with no replacement: Antlr, WebGrease, Modernizr, Respond, `System.Web.*`, Razor/WebPages packages, unobtrusive Ajax/validation (UI-only).

### Phase 8: Tests
- [ ] Unit: cart totals and merge, discount, checkout transaction + stock decrement + rollback on failure, search/price filters, rating average, password hashing/migration.
- [ ] Integration (`WebApplicationFactory` + SQL Server container or LocalDB): register -> login -> browse -> cart -> checkout -> admin sees order; 401 without token, 403 for customer on admin routes; ownership checks (customer A cannot touch customer B's wishlist/order).
- [ ] Parity check on the restored DB: product counts per category, search and price-filter results, order totals, report row counts, legacy vs new.

### Phase 9: Cutover
- [ ] Rehearse everything (migrations, password migration, image move) on a **copy** of production data.
- [ ] Back up the DB, apply migrations, deploy the API, smoke test with Swagger and a Postman collection committed to the repo.
- [ ] Run legacy and new side by side briefly; retire legacy only after sign-off.

### Optional Phase 10: keep a UI
Port Razor views to ASP.NET Core MVC calling the same services, or build a SPA/mobile client against the API. Not included in the estimate.

## 5. Suggested order of work (risk first)
1. Phase 0-1 (data layer, baseline migration) and Phase 2 (auth), because everything depends on them.
2. **Cart + checkout + orders** vertical slice (highest-risk code: static cart, client totals, `Max()+1`, no transaction), end to end with tests.
3. Catalog/home read endpoints.
4. Admin CRUD, files, dashboard.
5. Reports, cross-cutting hardening, cutover.

## 6. Risks and open decisions
- **Password migration is irreversible** after plaintext is dropped. Backup and dry run.
- **Schema quirks** (shadow FKs, `nvarchar(max)`, int money) may require data-changing migrations. Verify against the `.bak`.
- **Behaviour changes by design:** per-user cart in DB, server-side totals, stock decrement, real order status, customer order history.
- "Auto product update" (listed in the README) was **not found** in the code; clarify what it meant before scoping it.
- Crystal layouts may not match pixel-for-pixel.
- `Product` vs `Product1` split: the API separates public `products` and `admin/products`.
- Open questions for you: UI scope (API only?), auth choice, report approach, whether orders need statuses (dispatched/shipped/delivered), and whether stock should block checkout.

## 7. Verification checklist (definition of done)
- [ ] `dotnet build` and `dotnet test` pass.
- [ ] `dotnet ef database update` works on a fresh restore of the `.bak` and on an empty database.
- [ ] Swagger walk-through: register -> login -> filter products -> cart -> checkout -> admin views the order -> all three reports (JSON and PDF).
- [ ] Protected routes: 401 without token, 403 with a customer token on admin routes.
- [ ] `grep` finds no `TempShpData`, `TemData`, `Session[`, `CrystalDecisions`, `Max(`, or hard-coded connection strings in the new code.
- [ ] No plaintext password column remains and no DTO exposes a password or hash.
