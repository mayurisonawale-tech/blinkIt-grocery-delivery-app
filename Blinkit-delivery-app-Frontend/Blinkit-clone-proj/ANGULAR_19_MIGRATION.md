# Angular 18 → Angular 19 Migration

**Branch:** `feature/migration/angular-18-to-19`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 18.2.14 to Angular 19.2.25. The production build, development build and dev server all work. In a real browser the app boots, and all lazy-loaded modules render.
**Scope:** Only changes needed for the version upgrade. The **NgModule architecture is unchanged**: the app still starts with `platformBrowserDynamic().bootstrapModule(AppModule)`, and every component is still declared in its NgModule. No standalone components, no `@if`/`@for` control flow, no signals, no zoneless mode, no new build system, no state store.

---

## 1. Version comparison

| Package | Before (Angular 18) | After (Angular 19) | Why |
|---|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `^18.2.14` | `^19.2.25` | Framework upgrade |
| `@angular/compiler-cli` | `^18.2.14` | `^19.2.25` | Must match the framework |
| `@angular/cli` | `^18.2.21` | `^19.2.27` | CLI upgrade |
| `@angular-devkit/build-angular` | `^18.2.21` | `^19.2.27` | Build tooling upgrade |
| `typescript` | `~5.4.5` | `~5.8.3` | Angular 19 requires TypeScript `>=5.5 <5.9` |
| `zone.js` | `~0.14.10` | `~0.15.1` | Angular 19 requires `~0.15.0` |
| `ngx-bootstrap` | `^18.1.3` | `^19.0.2` | v18 only supports Angular 18 |
| `karma` | `~6.3.0` (6.3.20) | `~6.4.0` (6.4.4) | Angular 19's test builder requires karma `^6.4.0` |
| `rxjs` | `~7.8.0` | unchanged | Already compatible |
| `bootstrap`, `tslib`, other karma/jasmine packages | — | unchanged | Already compatible |

---

## 2. Steps performed and commands run

### Step 1: Check the starting point
```bash
git branch            # confirmed: feature/migration/angular-18-to-19, clean working tree
ng version            # Angular 18.2.14, CLI 18.2.21
ng build              # baseline build on Angular 18 → passed (initial bundle 426.55 kB)
```
The branch starts from `main`, which already includes the Angular 18 migration (PR #5).

### Step 2: Run the official Angular update (partly failed, see Step 3)
```bash
ng update @angular/core@19 @angular/cli@19
```
This **updated `package.json`** correctly (Angular 19.2, TypeScript 5.8.3, zone.js 0.15.1), but **the package install failed**, so the migration scripts didn't run:
```
npm error enoent spawn C:\WINDOWS\system32\cmd.exe ENOENT
npm error path ...\Blinkit-clone-proj\node_modules\@angular-devkit\build-angular\node_modules\@angular\build\node_modules\vite\node_modules\esbuild
```

### Step 3: Diagnose and fix the install failure (Windows path length)
- **Cause:** Angular 19's build tooling (`@angular/build` → `vite` → `esbuild`) puts `esbuild` deeper inside `node_modules` than earlier versions did. `esbuild` runs a setup script during install, which npm starts through `cmd.exe` *inside that folder*. With this project's location, that folder path is **274 characters**. `cmd.exe` cannot start inside a folder longer than Windows' 260-character limit (`MAX_PATH`), so npm reports `spawn cmd.exe ENOENT`. Windows' "LongPathsEnabled" setting doesn't help, because `cmd.exe` doesn't support long paths.
- **Other problems hit while fixing it:**
  - The first `npm install` retry used the **old `package-lock.json`**, which the failed update hadn't rewritten. It kept trying to keep the Angular 18 packages, which caused an `ERESOLVE` conflict. Fix: regenerate the lock file from the corrected `package.json`.
  - `ngx-bootstrap@18` (peer `@angular/*: ^18`) conflicted with Angular 19, so I changed it to `^19.0.2` in `package.json` before reinstalling.
- **Fix:** I temporarily mapped the project folder to a short drive letter with Windows' built-in `subst` command and ran a clean install from there. The files stay in the same folder; only the path npm sees is shorter. I removed the mapping afterwards.
  ```powershell
  subst X: "C:\Users\...\Blinkit-delivery-app-Frontend\Blinkit-clone-proj"   # map
  cd X:\
  # package-lock.json regenerated (removed, then recreated by npm install)
  npm install                                   # → added 966 packages
  npm install karma@~6.4.0                      # see Step 5
  subst X: /D                                   # mapping removed
  ```
  > ⚠️ You'll need this again **any time you run `npm install` for this project in its current folder** (after cloning, pulling, or switching branches). See section 5.

### Step 4: Run the Angular 19 migrations (the ones the failed update skipped)
```bash
# NG_DISABLE_VERSION_CHECK=1 makes ng update use the installed Angular 19 CLI.
# Without it, it downloads the newest CLI (v22), which refuses to run on Node 22.21.
NG_DISABLE_VERSION_CHECK=1 ng update @angular/cli  --migrate-only --from=18.2.21 --to=19.2.27 --allow-dirty
NG_DISABLE_VERSION_CHECK=1 ng update @angular/core --migrate-only --from=18.2.14 --to=19.2.25 --allow-dirty
```
`--migrate-only --from --to` is the official way to run a version's migrations after the packages are already installed. `--allow-dirty` was needed because `package.json` already had uncommitted changes.

| Migration | Type | What happened in this project |
|---|---|---|
| **Mark non-standalone components `standalone: false`** | Required | **12 components updated.** See below |
| Update `@angular/ssr` import paths | Required | No SSR. Nothing changed |
| Replace deprecated `angular.json` options | Required | Nothing to change |
| `ExperimentalPendingTasks` → `PendingTasks` | Required | Not used. Nothing changed |
| Add `BootstrapContext` in `main.server.ts` | Required | No SSR. Nothing changed |
| Migrate to the new build system (`use-application-builder`) | *Optional* | **Not run.** The webpack `browser` builder stays |
| `APP_INITIALIZER` → `provideAppInitializer` (`provide-initializer`) | *Optional* | **Not run** |

**Why `standalone: false` keeps the NgModule architecture:**
In Angular 19, **`standalone` defaults to `true`** for every `@Component`, `@Directive` and `@Pipe`. Without a change, Angular would treat the app's components as standalone, and declaring them in an NgModule's `declarations` would be a compile error. The migration adds `standalone: false` to each component that is declared in an NgModule, which keeps the exact same behaviour as Angular 18:

```ts
// Angular 18
@Component({
  selector: 'app-cart',
  templateUrl: './cart.component.html',
  styleUrls: ['./cart.component.scss']
})

// Angular 19
@Component({
  selector: 'app-cart',
  templateUrl: './cart.component.html',
  styleUrls: ['./cart.component.scss'],
  standalone: false
})
```
Updated components (all still declared in the same modules):
- `AppModule`: `AppComponent`, `HeaderComponent`, `HomeComponent`
- `AdminModule`: `AdminLoginComponent`, `AddCategoryComponent`, `AddProductComponent`
- `CatalogModule`: `CategoriesComponent`, `ProductsComponent`, `ProductDetailsComponent`, `CartComponent`
- `UserAuthModule`: `UserLoginComponent`, `UserRegisterComponent`

The migration also re-indented every `@Component({...})` block from 2 to 4 spaces. **I restored the original 2-space indentation**, so each file's diff is just the one added line (`standalone: false`) plus the comma before it.

### Step 5: Third-party and tooling compatibility
```bash
npm install ngx-bootstrap@^19.0.2     # set in package.json before the clean install
npm install karma@~6.4.0
```
- **ngx-bootstrap 19.0.2** is the Angular 19 release (peer `@angular/*: ^19.0.1`). The app only uses `ModalModule` / `BsModalService` / `BsModalRef`, whose API is the same.
- **karma 6.4**: `npm ls` reported `karma@6.3.20 invalid: "^6.4.0"`, required by Angular 19's `@angular/build` test builder. 6.3 → 6.4 is a minor update.
- After this, `npm ls --all` shows **no invalid dependencies**. The remaining "UNMET OPTIONAL" entries are optional add-ons this app doesn't use (SSR, i18n, service worker, macOS/Linux binaries).

### Step 6: Build errors
**None.** The project compiled on Angular 19 / TypeScript 5.8 without code fixes.

### Step 7: Verify
```bash
ng version                                     # Angular 19.2.25, CLI 19.2.27, Node 22.21.1 (supported)
ng build                                       # production
ng build --configuration development           # development
ng test --watch=false --browsers=ChromeHeadless
ng serve --port 4319                           # then rendered pages in headless Chrome
```
| Check | Result |
|---|---|
| Production build | ✅ Passes. Initial bundle 428.02 kB (Angular 18: 426.55 kB) |
| Development build | ✅ Passes |
| Browser: `/` | ✅ Renders `<app-root>`, `<app-header>`, `<app-home>` |
| Browser: `/user/login` (lazy `UserAuthModule`) | ✅ Renders `<app-user-login>` |
| Browser: `/admin/login` (lazy `AdminModule`) | ✅ Renders `<app-admin-login>` |
| Lazy-loaded chunks | ✅ Same three: `admin-module`, `catalog-module`, `user-auth-module` |
| NgModule architecture | ✅ All 5 NgModules unchanged; `main.ts` unchanged; no `standalone: true` anywhere |
| Builders | ✅ Still `browser` (webpack), `dev-server`, `extract-i18n`, `karma` |
| Unit tests | 4 passed / 9 failed, **the same result as on Angular 18** (see notes) |

---

## 3. Major Angular 19 changes and how they affect this project

| Angular 19 change | Effect here |
|---|---|
| **`standalone: true` is now the default** | `standalone: false` added to all 12 NgModule-declared components, so the NgModule architecture is preserved |
| Needs TypeScript 5.5–5.8, zone.js 0.15, Node 18.19+ / 20.11+ / 22 | TypeScript and zone.js upgraded. Node 22 supported |
| Build tooling nests `vite`/`esbuild` deeper in `node_modules` | Triggered the Windows path-length install failure (see section 5) |
| New `application` builder offered as optional migration | **Not run**. Webpack builder stays |
| `provideAppInitializer()` etc. offered as optional migration | **Not run** |
| Signals APIs (`input`, `output`, `model`, `linkedSignal`, `resource`) | Optional, not adopted |
| Incremental hydration, route-level render modes (SSR) | Not applicable (no SSR) |
| Zoneless change detection (still experimental) | Not adopted. zone.js stays |
| Strict standalone checks (`strictStandalone`), HMR for styles | Not enabled / no effect on the code |

---

## 4. Notes

1. **Bug that was already in the code (still not fixed, it isn't part of the upgrade):** `add-category.component.html` line 59 has `(ngSubmit)="onEditSubmit"`, missing `()`. Submitting the **Edit Category** form never calls the method. Angular warns about it as **NG8111**. The fix is `(ngSubmit)="onEditSubmit()"`.
2. **Unit tests:** The same 9 CLI scaffold specs fail as before, with `No provider for HttpClient` (and `AppComponent › should render title` checks the original scaffold title). These were already failing.
3. **Warning NG8107** (`modalRef?.hide()`, line 57) is still there from before. It's harmless.
4. **`/admin` on its own** shows only the header. That's expected: `AdminModule` has no route for an empty path (only `login`, `add-category`, `add-product/:categoryId`), and that is unchanged.

---

## 5. ⚠️ How to run `npm install` in this folder from now on

The project folder path is too long for Angular 19's dependencies on Windows (see Step 3). A plain `npm install` here fails with `spawn C:\WINDOWS\system32\cmd.exe ENOENT`. Use **one** of these options:

**Option A (permanent fix, recommended):** keep the project at a shorter path, for example:
```
C:\dev\blinkit\
```
Clone or move the repository there and run `npm install` as usual.

**Option B (no move):** map the folder to a short drive letter only while installing:
```powershell
subst X: "C:\Users\mayur\OneDrive\Desktop\All learning\ANGULAR\projects to upload on git\blinkIt-delivery-app-clone-migration\Blinkit-delivery-app-Frontend\Blinkit-clone-proj"
cd X:\
npm install
cd C:\
subst X: /D
```
After installing, `ng serve`, `ng build` and `ng test` work normally from the original folder.

(Keeping `node_modules` inside OneDrive also slows installs and can cause "EBUSY: resource busy or locked" warnings while OneDrive syncs. A folder outside OneDrive avoids both problems.)

---

## 6. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 18 → 19, CLI/devkit 18 → 19, TypeScript 5.4 → 5.8, zone.js 0.14 → 0.15, ngx-bootstrap 18 → 19, karma 6.3 → 6.4 |
| `package-lock.json` | Regenerated from scratch for the Angular 19 dependency tree |
| 12 component `.ts` files (listed in Step 4) | Added `standalone: false` |
| `ANGULAR_19_MIGRATION.md` | This document |

Files **not** changed: `angular.json`, `tsconfig*.json`, `main.ts`, all 5 NgModules (`app.module.ts`, `app-routing.module.ts`, `admin.module.ts`, `catalog.module.ts`, `user-auth.module.ts`), all templates, styles, services and the guard.

## 7. How to run
```bash
npm install     # see section 5 first!
ng serve        # dev server at http://localhost:4200
ng build        # production build
```
