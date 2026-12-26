# Angular 17 → Angular 18 Migration

**Branch:** `feature/migration/angular-17-to-18`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 17.3.12 to Angular 18.2.14. The production build, development build and dev server all work, and the app boots and renders in a real browser.
**Scope:** Only changes needed for the version upgrade. The **NgModule architecture is unchanged**: the app still starts with `platformBrowserDynamic().bootstrapModule(AppModule)`. No standalone components, no new `@if`/`@for` control flow, no signals, no zoneless mode, no new build system, no state store.

---

## 1. Version comparison

| Package | Before (Angular 17) | After (Angular 18) | Why |
|---|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `^17.3.12` | `^18.2.14` | Framework upgrade |
| `@angular/compiler-cli` | `^17.3.12` | `^18.2.14` | Must match the framework |
| `@angular/cli` | `^17.3.17` | `^18.2.21` | CLI upgrade |
| `@angular-devkit/build-angular` | `^17.3.17` | `^18.2.21` | Build tooling upgrade |
| `ngx-bootstrap` | `^12.0.0` | `^18.1.3` | v12 only supports Angular 17. ngx-bootstrap now uses Angular's version numbers, so it jumps from 12 to 18 |
| `typescript` | `~5.4.5` | unchanged | Angular 18 accepts TypeScript `>=5.4 <5.6` |
| `zone.js` | `~0.14.10` | unchanged | Angular 18 requires `~0.14.10` |
| `rxjs` | `~7.8.0` | unchanged | Already compatible |
| `bootstrap`, `tslib` | — | unchanged | Already compatible |

---

## 2. Steps performed and commands run

### Step 1: Check the starting point
```bash
git branch            # confirmed: feature/migration/angular-17-to-18, clean working tree
ng version            # Angular 17.3.12, CLI 17.3.17
ng build              # baseline build on Angular 17 → passed (initial bundle 404.40 kB)
```
The branch starts from `main`, which already includes the Angular 17 migration (PR #4).

### Step 2: Run the official Angular update
```bash
ng update @angular/core@18 @angular/cli@18
```
I ran it **without interactive input**, so only the **required** migrations were applied. The CLI downloaded a temporary Angular CLI 18.2.21 to run the update, updated the Angular packages, reinstalled `node_modules`, and ran these migrations:

| Migration | Type | What happened in this project |
|---|---|---|
| **Migrate to the new build system** (`use-application-builder`) | *Optional* | **Not run.** The project keeps the webpack `browser` builder. Switching would be a build-system change |
| Fix invalid two-way binding expressions | Required | None found. Nothing changed |
| **Replace deprecated HTTP modules with provider functions** | Required | Updated `src/app/app.module.ts`. See below |
| Update `afterRender` phase API | Required | Not used. Nothing changed |
| Add `BootstrapContext` in `main.server.ts` | Required | No server rendering. Nothing changed |

**HTTP change in `app.module.ts`:**
Angular 18 deprecates `HttpClientModule` (and `HttpClientTestingModule`, `HttpClientJsonpModule`, `HttpClientXsrfModule`). Their replacement is the `provideHttpClient()` provider function. The migration moved it **into the same `AppModule`**, so the app is still NgModule-based:

```ts
// Angular 17
import { HttpClientModule } from '@angular/common/http';
@NgModule({
  imports: [ BrowserModule, AppRoutingModule, HttpClientModule, RouterModule.forRoot(appRoutes), ... ],
  providers: [],
})

// Angular 18
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
@NgModule({
  imports: [ BrowserModule, AppRoutingModule, RouterModule.forRoot(appRoutes), ... ],
  providers: [ provideHttpClient(withInterceptorsFromDi()) ],
})
```
- `provideHttpClient()` registers the same `HttpClient` service that `HttpClientModule` used to provide. Every service that injects `HttpClient` works unchanged.
- `withInterceptorsFromDi()` keeps class-based `HTTP_INTERCEPTORS` working exactly as `HttpClientModule` did. This app has none today, but it keeps the same behaviour.
- The migration also squashed the whole `@NgModule({...})` decorator into a hard-to-read block. **I restored the original formatting**, so the diff shows only the real change (one import, one module removed, one provider added).

### Step 3: Upgrade third-party libraries
`ngx-bootstrap@12` declares Angular `^17` as a peer dependency. From this release on, ngx-bootstrap uses the same major version as Angular, so the Angular 18 release is **ngx-bootstrap 18** (peer `@angular/*: ^18.0.1`, `rxjs: ^6.5.3 || ^7.4.0`).
```bash
npm install ngx-bootstrap@^18.1.3
```
The app only uses `ModalModule`, `BsModalService` and `BsModalRef` from `ngx-bootstrap/modal`, and their API is the same. No code changes were needed.

I also checked that Angular 18's requirements are already met: TypeScript 5.4.5 (`>=5.4 <5.6`), zone.js 0.14.10 (`~0.14.10`), rxjs 7.8.2.

### Step 4: Build errors
**None.** The project compiled on Angular 18 without code fixes.

### Step 5: Verify
```bash
ng version                                     # Angular 18.2.14, CLI 18.2.21
ng build                                       # production
ng build --configuration development           # development
ng test --watch=false --browsers=ChromeHeadless
ng serve --port 4318                           # then loaded the page in headless Chrome
```
| Check | Result |
|---|---|
| Production build | ✅ Passes. Initial bundle 426.55 kB (Angular 17: 404.40 kB) |
| Development build | ✅ Passes |
| `ng serve` + browser render | ✅ Compiled. In headless Chrome the app booted and rendered `<app-header>`, `<app-home>` and `<router-outlet>`. This confirms the new `provideHttpClient` setup works at runtime |
| Lazy-loaded modules | ✅ Same three: `admin-module`, `catalog-module`, `user-auth-module` |
| NgModule architecture | ✅ `AppModule`, `AppRoutingModule`, `AdminModule`, `CatalogModule`, `UserAuthModule` unchanged in structure; `main.ts` unchanged |
| Builders | ✅ Still `browser` (webpack), `dev-server`, `extract-i18n`, `karma` |
| Node 22 | ✅ No longer shows the "unsupported" warning. Angular 18.2 supports Node 22 |
| Unit tests | 4 passed / 9 failed, **the same result as on Angular 17** (see notes) |

---

## 3. Major Angular 18 changes and how they affect this project

| Angular 18 change | Effect here |
|---|---|
| `HttpClientModule` deprecated in favour of `provideHttpClient()` | Migrated inside `AppModule` (still NgModule-based) |
| Needs TypeScript 5.4+, Node 18.19+ / 20.11+ / 22 | Already met |
| New `application` builder (esbuild + Vite) offered as an optional migration | **Not run**. The webpack builder stays |
| **Zoneless change detection** (experimental) | **Not adopted**. zone.js stays |
| `@if` / `@for` / `@defer` control flow is now stable | **Not adopted**. Templates keep `*ngIf` / `*ngFor` |
| Material 3, `@let` (18.1), route redirects as functions, event replay for SSR | Optional, not adopted |
| New extended diagnostic **NG8111** (uninvoked function in event binding) | Found a bug that was already in the code. See notes |

---

## 4. Notes

1. **Bug found by Angular 18's new check (not fixed, it isn't part of the upgrade):**
   `src/app/admin/add-category/add-category.component.html` line 59:
   ```html
   <form [formGroup]="editCategoryForm" (ngSubmit)="onEditSubmit">
   ```
   `onEditSubmit` has no `()`, so submitting the **Edit Category** form **never calls the method**. This has been in the code since the first commit. The fix is one character pair: `(ngSubmit)="onEditSubmit()"`. I left it unchanged because the brief was "only what's needed for the upgrade". It's a build **warning**, not an error.
2. **Unit tests:** The same 9 CLI scaffold specs fail as before, with `No provider for HttpClient` (they don't provide HttpClient in `TestBed`). `AppComponent › should render title` also still looks for the original scaffold title. These were already failing. (If they're fixed later, the Angular 18 way to supply HttpClient in tests is `providers: [provideHttpClient(), provideHttpClientTesting()]`.)
3. **Warning NG8107** in `add-category.component.html` line 57 (`modalRef?.hide()`) is still there from before. It's harmless.
4. **Node.js:** Angular 18.2 supports Node `^18.19.1 || ^20.11.1 || ^22.0.0`. Node 22 on this machine is now officially supported. Node 20 or 22 is fine for CI/hosting.

---

## 5. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 17 → 18, CLI/devkit 17 → 18, ngx-bootstrap 12 → 18 |
| `package-lock.json` | Regenerated for the new dependency tree |
| `src/app/app.module.ts` | `HttpClientModule` (import) → `provideHttpClient(withInterceptorsFromDi())` (provider) |
| `ANGULAR_18_MIGRATION.md` | This document |

Files **not** changed: `angular.json`, `tsconfig*.json`, `main.ts`, every feature/routing module, all components, templates, styles, services and the guard.

## 6. How to run
```bash
npm install
ng serve        # dev server at http://localhost:4200
ng build        # production build
```
