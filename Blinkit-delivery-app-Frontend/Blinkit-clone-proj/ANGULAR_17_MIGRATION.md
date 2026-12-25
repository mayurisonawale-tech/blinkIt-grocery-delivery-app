# Angular 16 → Angular 17 Migration

**Branch:** `feature/migration/angular-16-to-17`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 16.2.12 to Angular 17.3.12. The production build, development build and dev server (`ng serve`) all work.
**Scope:** Only changes needed for the version upgrade. The **NgModule architecture is unchanged**: the app still starts with `platformBrowserDynamic().bootstrapModule(AppModule)`. No standalone components, no new `@if`/`@for` control flow, no signals, no new build system, no state store.

---

## 1. Version comparison

| Package | Before (Angular 16) | After (Angular 17) | Why |
|---|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `^16.2.12` | `^17.3.12` | Framework upgrade |
| `@angular/compiler-cli` | `^16.2.12` | `^17.3.12` | Must match the framework |
| `@angular/cli` | `^16.2.16` | `^17.3.17` | CLI upgrade |
| `@angular-devkit/build-angular` | `^16.2.16` | `^17.3.17` | Build tooling upgrade |
| `typescript` | `~4.9.5` | `~5.4.5` | Angular 17 requires TypeScript `>=5.2 <5.5` |
| `zone.js` | `~0.13.3` | `~0.14.10` | Angular 17 requires `~0.14.0` |
| `ngx-bootstrap` | `^11.0.2` | `^12.0.0` | v11 only supports Angular 16 |
| `rxjs` | `~7.8.0` | unchanged | Already compatible |
| `bootstrap`, `tslib` | — | unchanged | Already compatible |

---

## 2. Steps performed and commands run

### Step 1: Check the starting point
```bash
git branch            # confirmed: feature/migration/angular-16-to-17, clean working tree
ng version            # Angular 16.2.12, CLI 16.2.16
ng build              # baseline build on Angular 16 → passed
```
The branch starts from `main`, which already includes the Angular 16 migration (PR #3).

### Step 2: Run the official Angular update
```bash
ng update @angular/core@17 @angular/cli@17
```
The CLI downloaded a temporary Angular CLI 17.3.17 to run the update. It updated the Angular packages, **TypeScript (4.9 → 5.4)** and **zone.js (0.13 → 0.14)**, installed them, and ran Angular's automatic migration scripts:

| Migration | What happened in this project |
|---|---|
| Replace `@nguniversal/builders` / `@nguniversal/*` with `@angular/ssr` | No server-side rendering. Nothing changed. |
| **Replace deprecated options in `angular.json`** | `browserTarget` renamed to `buildTarget` in the `serve` (production + development) and `extract-i18n` targets. Same meaning, new name. |
| Add `browser-sync` for the SSR dev server | Not used. Nothing changed. |
| Escape `@` and `}` in templates (new control-flow syntax) | No template text needed escaping. Nothing changed. |
| Move `TransferState` imports to `@angular/core` | Not used. Nothing changed. |
| Remove `useJit` / `missingTranslation` compiler options | Not used. Nothing changed. |
| Fix invalid two-way binding expressions | None found. Nothing changed. |

`angular.json` change:
```json
// Angular 16
"production":  { "browserTarget": "Blinkit-clone-proj:build:production" },
"development": { "browserTarget": "Blinkit-clone-proj:build:development" }
// Angular 17
"production":  { "buildTarget": "Blinkit-clone-proj:build:production" },
"development": { "buildTarget": "Blinkit-clone-proj:build:development" }
```

### Step 3: Upgrade third-party libraries
`ngx-bootstrap@11` declares Angular `^16` as a peer dependency. `ngx-bootstrap@12.0.0` is the Angular 17 release (peer `@angular/*: ^17.0.0`, `rxjs: ^6.5.3 || ^7.4.0`).
```bash
npm install ngx-bootstrap@^12.0.0
```
The app only uses `ModalModule`, `BsModalService` and `BsModalRef` from `ngx-bootstrap/modal`, and their API is the same in v12. No code changes were needed.

I also checked that Angular 17's requirements are met: TypeScript 5.4.5 (`@angular/compiler-cli` accepts `>=5.2 <5.5`), zone.js 0.14.10 (`@angular/core` needs `~0.14.0`) and rxjs 7.8.2.

### Step 4: Build errors
**None.** The project compiled on Angular 17 and TypeScript 5.4 without any code changes.

### Step 5: Verify
```bash
ng version                                     # Angular 17.3.12, CLI 17.3.17
ng build                                       # production
ng build --configuration development           # development
ng serve --port 4317                           # dev server, then requested http://localhost:4317/
ng test --watch=false --browsers=ChromeHeadless
```
| Check | Result |
|---|---|
| Production build | ✅ Passes. Initial bundle 404.40 kB (Angular 16: 395.23 kB) |
| Development build | ✅ Passes |
| `ng serve` | ✅ "Compiled successfully". The page returned HTTP 200 with `<app-root>`. This confirms the renamed `buildTarget` works |
| Lazy-loaded modules | ✅ Same three: `admin-module`, `catalog-module`, `user-auth-module` |
| NgModule architecture | ✅ `AppModule`, `AppRoutingModule`, `AdminModule`, `CatalogModule`, `UserAuthModule` unchanged; `main.ts` unchanged |
| Builders | ✅ Still `browser` (webpack), `dev-server`, `extract-i18n`, `karma` |
| Unit tests | 4 passed / 9 failed, **the same result as on Angular 16** (see notes) |

---

## 3. Major Angular 17 changes and how they affect this project

| Angular 17 change | Effect here |
|---|---|
| Needs Node 18.13+ / 20.9+, TypeScript 5.2+, zone.js 0.14 | TypeScript and zone.js upgraded |
| `browserTarget` → `buildTarget` in `angular.json` | Renamed automatically |
| **New built-in control flow** (`@if`, `@for`, `@switch`) | **Not adopted**. Templates keep `*ngIf` / `*ngFor`, which still work. (The optional `ng generate @angular/core:control-flow` was **not** run.) |
| **Deferrable views** (`@defer`) | Optional, not adopted |
| **New `application` builder (esbuild + Vite)** is the default for *new* projects | **Not switched**. Existing projects keep the webpack `browser` builder, which is fully supported in v17 |
| Standalone is the default for *new* projects | **Not adopted**. The app stays on NgModules as requested |
| Signals are stable | Optional, not adopted |
| New logo/docs site (angular.dev) | No code impact |

---

## 4. Notes

1. **Unit tests:** The same 9 CLI scaffold specs fail as before, with `No provider for HttpClient` (they don't import `HttpClientTestingModule`). `AppComponent › should render title` also still looks for the original scaffold title. These were already failing and aren't part of the upgrade.
2. **Warning NG8107** in `add-category.component.html` line 57 (`modalRef?.hide()`) is still there from before. It's a harmless warning.
3. **Node.js:** Angular 17 supports Node `^18.13.0 || ^20.9.0`. The build was run on Node 22, which works but shows an "unsupported" warning. Use **Node 20** for CI/hosting.

---

## 5. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 16 → 17, CLI/devkit 16 → 17, TypeScript 4.9 → 5.4, zone.js 0.13 → 0.14, ngx-bootstrap 11 → 12 |
| `package-lock.json` | Regenerated for the new dependency tree |
| `angular.json` | `browserTarget` → `buildTarget` (3 places) |
| `ANGULAR_17_MIGRATION.md` | This document |

Files **not** changed: all source code under `src/` (components, templates, styles, services, guard, every NgModule, `main.ts`), `tsconfig*.json`.

## 6. How to run
```bash
npm install
ng serve        # dev server at http://localhost:4200
ng build        # production build
```
