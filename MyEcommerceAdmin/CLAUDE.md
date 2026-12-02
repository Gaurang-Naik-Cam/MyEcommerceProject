# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single ASP.NET MVC 5 / .NET Framework 4.8 web app (`MyEcommerceAdmin.csproj`, solution `../MyEcommerceProject.sln`) that contains **both** the customer storefront and the admin back office. Despite the project name, there is no separate admin project. EF6 code-first on SQL Server; Crystal Reports for PDF reports. Windows-only (IIS Express / Visual Studio); no CI, no tests, no linter.

## Build / run / database

- Build and run from Visual Studio (F5, IIS Express), or `msbuild MyEcommerceProject.sln /restore` from a VS Developer prompt. NuGet packages restore into `../packages`.
- **There is no test project.** Do not claim tests pass; verify by building and exercising the pages.
- Database: connection string `MyEcommerceDbContext` in `Web.config` is hard-coded to `Data Source=GAURANGSMACHINE;Initial Catalog=R49_MyEcommerceDB;Integrated Security=True`. On another machine, edit it and restore `../R49_MyEcommerceDB.bak` (the quickest way to get seed data), or use Package Manager Console: `Update-Database`.
- Migrations: only one exists (`202207161616362_ScriptA`), `AutomaticMigrationsEnabled = false`, `Seed()` is empty. Add schema changes with `Add-Migration <Name>` then `Update-Database`.
- Crystal Reports needs the CR runtime (v13.0.4000) installed on the machine, referenced by GAC rather than NuGet.

## Architecture (the non-obvious parts)

**Routing and layouts.** One default route `{controller}/{action}/{id}` → `Home/Index`; no areas. The storefront/admin split is by controller and by layout, not by URL prefix:
- Storefront views set `Layout = "~/Views/Shared/_Layout1.cshtml"` explicitly (Home, Account, Product1, MyCart, CheckOut, WishList, ThankYou).
- Everything else inherits `_Layout.cshtml` from `Views/_ViewStart.cshtml` (the SB-Admin theme).
- Storefront controllers: `Home`, `Account`, `Profile`, `Product1`, `MyCart`, `CheckOut`, `WishList`, `ThankYou`. Admin controllers: `admin_Login`, `Dashboard`, `Product`, `Category`, `SubCategory`, `Supplier`, `Customer`, `Employee`, `Order`, `Reports`. `Product` (admin CRUD) and `Product1` (storefront catalog) are intentionally different controllers.

**Data access.** Each controller news up its own `MyEcommerceDbContext db` field (`Models/EcommerceDbModels.cs`); there is no repository/service layer or DI. Entities live in `Models/`; `*VM.cs` files are view models. Controllers use `FormCollection` heavily and hand-roll primary keys (e.g. `CheckOutController.PlaceOrder` computes `Max(id) + 1` for ShippingDetail, Payment and Order, then calls `SaveChanges()` after each insert, with no transaction).

**Session / cart state is stored in static fields, not per-user.** `Models/TempShpData` (`UserID`, `items` = the cart as `List<OrderDetail>`) and `Models/TemData` (`EmpID`) are `static`, so they are shared by every visitor in the app domain. `Session["username"]` is the only per-user value, and both customer login (`AccountController`) and admin login (`admin_LoginController`) write to that same key. `LoadDataController` is actually a static extension-method class, not a controller: `this.GetDefaultData()` fills `ViewBag` (cart box, item count, totals, wishlist count) and is called by storefront actions before returning a view. Keep this in mind before touching login, cart, checkout or the layouts that read those ViewBag values. Fixing it means moving these into `Session`.

**Auth.** Hand-rolled: plaintext username/password comparison against `Customers` and `admin_Login` tables; no `[Authorize]`, no hashing, no role enforcement on admin controllers (a `Role` entity exists but is unused for access control). Treat this as known tech debt rather than a pattern to copy.

**Reports.** `ReportsController` runs raw SQL joins via `SqlDataAdapter` into a `DataSet`, loads `Reports/{Stocks,Customers,Sales}.rpt`, and streams a PDF. These actions use their **own hard-coded connection string** (`Data Source=.;...R49_MyEcommerceDB`), separate from `Web.config`. When changing the DB server, update both. There is no `Views/Reports` content beyond the index.

## Conventions and gotchas

- The `.csproj` is old-style, with files listed explicitly (`<Compile Include=...>`, `<Content Include=...>`). Adding a controller, model or view outside Visual Studio requires adding it to `MyEcommerceAdmin.csproj`, or it will not build or deploy.
- `DashboardController` is in namespace `IMS_Project.Controllers` (copied from another project); it still routes normally.
- `Content/CSS`, `Content/JS` (SB-Admin, Flot, Morris), `Content/MyContent` (storefront theme) and `Scripts` are vendored; don't edit them for app changes. App-specific scripts are `Content/JS/MyCustom.js`, `app.js` and `sidebar.js`.
- `bin/`, `obj/`, `.vs/` and `../packages/` are checked in and there is no git repository here, so there is no history to fall back on; back up before large edits.
- `../myecommerce.md` is empty. `../README.md` only lists features: client + admin sides, login/logout, search, category and price filters, cart, checkout (cash on delivery only), auto product update.
