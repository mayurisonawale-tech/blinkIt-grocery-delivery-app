# Angular 15 → Angular 16 Migration

**Branch:** `feature/migration/angular-15-to-16`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 15.2.10 to Angular 16.2.12. The production and development builds both pass.
**Scope:** Only changes needed for the version upgrade. The **NgModule architecture is unchanged**: the app still starts with `platformBrowserDynamic().bootstrapModule(AppModule)`. No standalone components, no signals, no state store, no refactoring.

---

## 1. Version comparison

| Package | Before (Angular 15) | After (Angular 16) | Why |
|---|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `^15.2.10` | `^16.2.12` | Framework upgrade |
| `@angular/compiler-cli` | `^15.2.10` | `^16.2.12` | Must match the framework |
| `@angular/cli` | `^15.2.11` | `^16.2.16` | CLI upgrade |
| `@angular-devkit/build-angular` | `^15.2.11` | `^16.2.16` | Build tooling upgrade |
| `zone.js` | `~0.11.4` (0.11.8) | `~0.13.3` | Angular 16 requires `~0.13.0` |
| `ngx-bootstrap` | `^10.3.0` | `^11.0.2` | v10 only supports Angular 15 |
| `typescript` | `~4.9.5` | unchanged | Angular 16 accepts TypeScript 4.9.3 – 5.1 |
| `rxjs` | `~7.8.0` | unchanged | Already compatible (`^7.4.0`) |
| `bootstrap`, `tslib` | — | unchanged | Already compatible |

---

## 2. Steps performed and commands run

### Step 1: Check the starting point
```bash
git branch            # confirmed: feature/migration/angular-15-to-16, clean working tree
ng version            # Angular 15.2.10, CLI 15.2.11
ng build              # baseline build on Angular 15 → passed
```
The branch starts from `main`, which already includes the Angular 15 migration (PR #2). The app built successfully before any change, so any later error comes from the upgrade.

### Step 2: Run the official Angular update
```bash
ng update @angular/core@16 @angular/cli@16
```
The CLI first downloaded a temporary Angular CLI 16.2.16 to run the update. It then updated the Angular packages and **zone.js (0.11 → 0.13)** in `package.json`, installed them, and ran Angular's automatic migration scripts:

| Migration | What happened in this project |
|---|---|
| Remove `defaultProject` | Already removed during the v14 migration. Nothing changed. |
| Replace `defaultCollection` with `schematicCollections` | Not used. Nothing changed. |
| Disable `buildOptimizer` on the `server` builder | No server-side rendering. Nothing changed. |
| **Remove deprecated guard/resolver interfaces** | Updated `src/app/services/auth.guard.ts`. See below. |
| `moduleId` on `@Component` is deprecated | Not used. Nothing changed. |

**Guard change in `auth.guard.ts`:**
Angular 15.2 deprecated the `CanActivate`, `CanDeactivate`, `Resolve` (and similar) **interfaces**, in favour of plain functions. The migration removed only the `implements CanActivate` clause and its import:

```ts
// Angular 15
import { ActivatedRouteSnapshot, CanActivate, Router, RouterStateSnapshot, UrlTree } from '@angular/router';
export class AuthGuard implements CanActivate { ... }

// Angular 16
import { ActivatedRouteSnapshot, Router, RouterStateSnapshot, UrlTree } from '@angular/router';
export class AuthGuard { ... }
```
- The guard is **still the same injectable class** with the same `canActivate()` method and logic.
- `catalog.module.ts` still uses it exactly as before: `canActivate: [AuthGuard]`.
- It was **not** converted to a functional guard (`CanActivateFn`), because that would be an architectural change.
- I also removed an extra space the migration left in `class AuthGuard  {`. That is formatting only.

### Step 3: Upgrade third-party libraries
`ngx-bootstrap@10` declares Angular `^15` as a peer dependency. `ngx-bootstrap@11` is the Angular 16 release (peer `@angular/*: ^16.0.0`, `rxjs: ^7.6.0`). The project already has rxjs 7.8, so nothing else needed upgrading.
```bash
npm install ngx-bootstrap@^11.0.2
```
The app only uses `ModalModule`, `BsModalService` and `BsModalRef` from `ngx-bootstrap/modal`. Their API is the same in v11, so no code changes were needed.

I also checked that TypeScript 4.9.5 (`@angular/compiler-cli` accepts `>=4.9.3 <5.2`) and zone.js 0.13.3 (`@angular/core` needs `~0.13.0`) meet Angular 16's requirements.

### Step 4: Build errors
**None.** Unlike the earlier upgrades, Angular 16 compiled the project without any code fixes.

### Step 5: Verify
```bash
ng version                                     # Angular 16.2.12, CLI 16.2.16
ng build                                       # production
ng build --configuration development           # development
ng test --watch=false --browsers=ChromeHeadless
```
| Check | Result |
|---|---|
| Production build | ✅ Passes. Initial bundle 395.23 kB (Angular 15: 387.48 kB) |
| Development build | ✅ Passes |
| Lazy-loaded modules | ✅ Same three: `admin-module`, `catalog-module`, `user-auth-module` |
| NgModule architecture | ✅ `AppModule`, `AppRoutingModule`, `AdminModule`, `CatalogModule`, `UserAuthModule` unchanged; `main.ts` unchanged |
| Unit tests | 4 passed / 9 failed, **the same result as on Angular 15** (see notes) |

---

## 3. Major Angular 16 changes and how they affect this project

| Angular 16 change | Effect here |
|---|---|
| Needs Node 16.14+ / 18.10+, TypeScript 4.9.3+, zone.js 0.13 | zone.js upgraded. TypeScript already OK |
| Class-based guard/resolver **interfaces** deprecated | `implements CanActivate` removed. The class guard still works unchanged |
| **Signals** (developer preview) | Optional new feature, **not adopted** |
| `takeUntilDestroyed`, `DestroyRef` | Optional, not adopted |
| Required inputs (`@Input({ required: true })`) | Optional, not adopted |
| Router inputs binding (`withComponentInputBinding`) | Optional, not adopted |
| esbuild-based builder (developer preview) | **Not switched**. The project keeps the default webpack `browser` builder to avoid build-system changes |
| Standalone project schematics | **Not adopted**. The app stays on NgModules as requested |
| Removal of `ngcc` / View Engine library support | No impact. All libraries in use are Ivy-compiled |

---

## 4. Notes

1. **Unit tests:** The same 9 CLI scaffold specs fail as before, with `No provider for HttpClient` (they don't import `HttpClientTestingModule`). `AppComponent › should render title` also still looks for the original scaffold title. These were already failing and aren't part of the upgrade.
2. **Warning NG8107** in `add-category.component.html` line 57 (`modalRef?.hide()`) is still there from before. It's a harmless warning.
3. **Node.js:** Angular 16 supports Node `^16.14.0 || ^18.10.0`. The build was run on Node 22, which works but shows an "unsupported" warning. Use **Node 18** for CI/hosting.
4. **Build time:** one development build on this machine took unusually long (~68 min), but a re-run finished in 6.7 s. The slowness came from the local environment (OneDrive sync / antivirus scanning), not from Angular 16.

---

## 5. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 15 → 16, CLI/devkit 15 → 16, zone.js 0.11 → 0.13, ngx-bootstrap 10 → 11 |
| `package-lock.json` | Regenerated for the new dependency tree |
| `src/app/services/auth.guard.ts` | Removed deprecated `CanActivate` interface import and `implements` clause |
| `ANGULAR_16_MIGRATION.md` | This document |

Files **not** changed: `angular.json`, `tsconfig*.json`, `main.ts`, `app.module.ts`, every feature module and routing module, all components, templates, styles and other services.

## 6. How to run
```bash
npm install
ng serve        # dev server at http://localhost:4200
ng build        # production build
```
