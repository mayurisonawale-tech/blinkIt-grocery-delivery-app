# Angular 14 → Angular 15 Migration

**Branch:** `feature/migration/angular-14-to-15`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 14.3.0 to Angular 15.2.10. The production and development builds both pass.
**Scope:** Only changes needed for the version upgrade. The **NgModule architecture is unchanged**: no standalone components, no `bootstrapApplication`, no state store, no refactoring.

---

## 1. Version comparison

| Package | Before (Angular 14) | After (Angular 15) | Why |
|---|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `^14.3.0` | `^15.2.10` | Framework upgrade |
| `@angular/compiler-cli` | `^14.3.0` | `^15.2.10` | Must match the framework |
| `@angular/cli` | `^14.2.13` | `^15.2.11` | CLI upgrade |
| `@angular-devkit/build-angular` | `^14.2.13` | `^15.2.11` | Build tooling upgrade |
| `typescript` | `~4.6.2` (4.6.4) | `~4.9.5` | Angular 15 requires TypeScript 4.8 or 4.9 |
| `ngx-bootstrap` | `^9.0.0` | `^10.3.0` | v9 only supports Angular 14 |
| `rxjs` | `~7.5.0` (7.5.7) | `~7.8.0` (7.8.2) | Required by ngx-bootstrap 10 (needs 7.6+) |
| `zone.js` | `~0.11.4` | unchanged | Angular 15 still supports `~0.11.4` |
| `bootstrap`, `tslib` | — | unchanged | Already compatible |

---

## 2. Steps performed and commands run

### Step 1: Check the starting point
```bash
git branch            # confirmed: feature/migration/angular-14-to-15, clean working tree
ng version            # Angular 14.3.0, CLI 14.2.13, TypeScript 4.6.4
ng build              # baseline build on Angular 14 → passed
```
I checked that the branch was based on `main` (which already includes the Angular 14 migration) and that the app built before changing anything. Any error after this point is therefore caused by the upgrade.

### Step 2: Run the official Angular update
```bash
ng update @angular/core@15 @angular/cli@15
```
This updated the Angular packages and **TypeScript (4.6 → 4.9)** in `package.json`, installed them, and then ran Angular's automatic migration scripts:

| Migration | What happened in this project |
|---|---|
| **Remove default Browserslist config** | Deleted `.browserslistrc`. Its browser list matched Angular 15's built-in default, so the file was redundant. The app still targets the same browsers. |
| **Remove `require.context` from Karma `test.ts`** | Removed the `declare const require` block and the `require.context(...)` lines from `src/test.ts`. From Angular 15 the Karma builder finds `*.spec.ts` files on its own. |
| **TypeScript `target` and `useDefineForClassFields`** | `tsconfig.json`: `"target"` changed `es2020` → `ES2022`, and `"useDefineForClassFields": false` was added. The Angular CLI already uses these values internally. Setting them in the file keeps the editor and the build in agreement. `useDefineForClassFields: false` keeps class properties working the way they did before. |
| Remove `renderModule` from `@angular/platform-server` | No server-side rendering here. Nothing changed. |
| Remove unsupported `angular.json` options | None were used. Nothing changed. |
| Remove `relativeLinkResolution` from the Router | Not used. Nothing changed. |
| Replace `RouterLinkWithHref` with `RouterLink` | Not used. Nothing changed. |

### Step 3: Upgrade third-party libraries
`ngx-bootstrap@9` declares Angular `^14` as a peer dependency. I checked each 10.x release:

| ngx-bootstrap | Angular peer | rxjs peer |
|---|---|---|
| 10.0.0 | still `^14` (npm refused to install it) | `^7.4.0` |
| 10.1.0 – 10.3.0 | `^15` ✅ | `^7.6.0` |

Every real Angular 15 release of ngx-bootstrap needs rxjs 7.6 or newer, so I upgraded both together:
```bash
npm install ngx-bootstrap@^10.3.0 rxjs@~7.8.0
```
- rxjs 7.5 → 7.8 is a minor update with no breaking changes, and 7.8 is what new Angular 15 projects use.
- The app only uses `ModalModule`, `BsModalService` and `BsModalRef` from `ngx-bootstrap/modal`. Their API is the same in v10, so no code changes were needed.

### Step 4: Fix the build errors from the upgrade
The first Angular 15 build failed with:
```
error TS2307: Cannot find module 'console' or its corresponding type declarations.
  src/app/admin/add-category/add-category.component.ts:4  import { error } from 'console';
  src/app/admin/add-product/add-product.component.ts:4    import { error } from 'console';
```
Both lines were accidental editor auto-imports from Node.js's `console` module, which doesn't exist in a browser app. The newer compiler no longer resolves it. The imported `error` was never used: every `error` in those files is either a callback parameter (`error: (error) => …`) or the browser's own `console.error(...)`. **I deleted the two import lines**, and nothing else in those files changed.

### Step 5: Verify
```bash
ng version                                     # Angular 15.2.10, CLI 15.2.11
ng build                                       # production
ng build --configuration development           # development
ng test --watch=false --browsers=ChromeHeadless
```
| Check | Result |
|---|---|
| Production build | ✅ Passes. Initial bundle 387.48 kB (Angular 14: 381.64 kB) |
| Development build | ✅ Passes |
| Lazy-loaded modules | ✅ Same three: `admin-module`, `catalog-module`, `user-auth-module` |
| NgModule architecture | ✅ `AppModule`, `AppRoutingModule`, `AdminModule`, `CatalogModule`, `UserAuthModule` all unchanged. No standalone APIs, no store |
| Unit tests | 4 passed / 9 failed, **the same result as on Angular 14** (see notes) |

---

## 3. Major Angular 15 changes and how they affect this project

| Angular 15 change | Effect here |
|---|---|
| Needs TypeScript 4.8+ and Node 14.20 / 16.13 / 18.10+ | TypeScript upgraded to 4.9.5 |
| CLI generates a smaller project setup (no `.browserslistrc`, simpler `test.ts`) | Applied automatically by the migrations |
| ES2022 build target | `tsconfig.json` updated; class-field behaviour kept the same |
| `RouterLinkWithHref` merged into `RouterLink`; `relativeLinkResolution` removed | Not used here, no impact |
| Standalone APIs are now stable | **Not adopted on purpose**. The app stays on NgModules as requested |
| Directive composition API, `NgOptimizedImage` | Optional new features, not adopted |
| `UntypedFormBuilder` (from the v14 migration) | Still supported. The forms keep working unchanged |

---

## 4. Notes

1. **Unit tests:** The same 9 scaffold specs fail as before. They don't import `HttpClientTestingModule` (and some also need `ModalModule` / `RouterTestingModule`), so they fail with `No provider for HttpClient`. In Angular 15 the form builder no longer needs an explicit provider, so that earlier error is gone, but the specs still lack `HttpClient`. This was already broken and isn't part of the upgrade.
2. **Warning NG8107** in `add-category.component.html` line 57 (`modalRef?.hide()`) is still there from before. It's a harmless warning, not an error.
3. **Node.js:** Angular 15 supports Node `^14.20.0 || ^16.13.0 || ^18.10.0`. The build was run on Node 22, which works but shows an "unsupported" warning. Use **Node 18** for CI/hosting.
4. **Browser support:** removing `.browserslistrc` doesn't change which browsers are supported. To customise the list later, create the file again (`ng generate config browserslist`).

---

## 5. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 14 → 15, CLI/devkit 14 → 15, TypeScript 4.6 → 4.9, ngx-bootstrap 9 → 10, rxjs 7.5 → 7.8 |
| `package-lock.json` | Regenerated for the new dependency tree |
| `tsconfig.json` | `target` → `ES2022`, added `useDefineForClassFields: false` |
| `src/test.ts` | Removed the no-longer-needed `require.context` test loader |
| `.browserslistrc` | Deleted (matched the Angular 15 default) |
| `src/app/admin/add-category/add-category.component.ts` | Removed unused `import { error } from 'console'` |
| `src/app/admin/add-product/add-product.component.ts` | Removed unused `import { error } from 'console'` |
| `ANGULAR_15_MIGRATION.md` | This document |

Files **not** changed: `angular.json`, `main.ts`, `app.module.ts`, every feature module and routing module, all templates, styles and services.

## 6. How to run
```bash
npm install
ng serve        # dev server at http://localhost:4200
ng build        # production build
```
