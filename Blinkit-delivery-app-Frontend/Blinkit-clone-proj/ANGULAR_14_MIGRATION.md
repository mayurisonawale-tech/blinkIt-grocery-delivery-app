# Angular 13 → Angular 14 Migration

**Branch:** `migration/angular-13-to-14`
**Project:** `Blinkit-delivery-app-Frontend/Blinkit-clone-proj`
**Result:** Upgraded from Angular 13.3.12 to Angular 14.3.0. The production and development builds both pass.

---

## 1. Version comparison

| Package | Before (Angular 13) | After (Angular 14) |
|---|---|---|
| `@angular/core`, `common`, `compiler`, `forms`, `router`, `animations`, `platform-browser`, `platform-browser-dynamic` | `~13.3.0` (installed 13.3.12) | `^14.3.0` (installed 14.3.0) |
| `@angular/compiler-cli` | `~13.3.0` | `^14.3.0` |
| `@angular/cli` | `~13.3.11` | `^14.2.13` |
| `@angular-devkit/build-angular` | `~13.3.11` | `^14.2.13` |
| `ngx-bootstrap` | `^8.0.0` | `^9.0.0` |
| `typescript` | `~4.6.2` (4.6.4) | unchanged. Angular 14 supports TS 4.6–4.8 |
| `rxjs` | `~7.5.0` | unchanged. Angular 14 supports rxjs 6.5+ / 7.4+ |
| `zone.js` | `~0.11.4` | unchanged. Angular 14 supports `~0.11.4` |
| TypeScript compile `target` | `es2017` | `es2020` |

---

## 2. Steps performed

### Step 1: Check the starting point
- The working tree was clean on `main`, and `ng version` reported Angular 13.3.12 / CLI 13.3.11.
- I ran a production build (`ng build`) on Angular 13 first. It succeeded, which gives a known-good baseline. Any error after the upgrade therefore comes from the migration, not from older problems.

### Step 2: Create the migration branch
```bash
git checkout -b migration/angular-13-to-14
```
All work happens on a separate branch, so `main` stays untouched and deployable.

### Step 3: Run the official update command
```bash
ng update @angular/core@14 @angular/cli@14
```
`ng update` does more than bump version numbers. It also runs the **migration schematics** that ship with each package, which rewrite the code and config for the new version. Each migration it ran:

| Migration | What it did in this project |
|---|---|
| Remove `defaultProject` from workspace config | Deleted `"defaultProject": "Blinkit-clone-proj"` from `angular.json`. In v14 the CLI works out the project from the current folder, so the option is deprecated. |
| Remove `showCircularDependencies` | Not used here. Nothing changed. |
| Replace `defaultCollection` with `schematicCollections` | Not used here. Nothing changed. |
| Change version prefix `~` → `^` | Angular packages in `package.json` now use `^`, so later 14.x minor releases are accepted. |
| Remove `package.json` from library secondary entry points | No libraries in this workspace. Nothing changed. |
| Update TypeScript target to ES2020 | `tsconfig.json` `"target": "es2017"` → `"es2020"`. Angular 14 ships ES2020 code, and every browser Angular 14 supports runs ES2020. |
| `entryComponents` no longer needed | None found. Nothing changed. |
| Strict `pathMatch` type on `Routes` | `pathMatch` is now typed as `'full' \| 'prefix'` rather than `string`. The route arrays here are already typed as `Routes`, so nothing needed changing. |
| **Typed Forms opt-out** | See Step 4. |

### Step 4: Typed Reactive Forms (the biggest v14 change)
Angular 14 adds **strictly typed reactive forms**. `FormBuilder`, `FormGroup` and `FormControl` now infer value types. For example, `form.value.email` is typed `string | null` instead of `any`. Existing code that relied on `any` could stop compiling. To keep the old behaviour, the migration replaced `FormBuilder` with its new untyped alias `UntypedFormBuilder` in five components:

- `src/app/admin/admin-login/admin-login.component.ts`
- `src/app/admin/add-category/add-category.component.ts`
- `src/app/admin/add-product/add-product.component.ts`
- `src/app/user-auth/components/user-login/user-login.component.ts`
- `src/app/user-auth/components/user-register/user-register.component.ts`

```ts
// Angular 13
import { FormBuilder, Validators } from '@angular/forms';
constructor(private fb: FormBuilder, ...) {}

// Angular 14 (after migration)
import { UntypedFormBuilder, Validators } from '@angular/forms';
constructor(private fb: UntypedFormBuilder, ...) {}
```
These forms behave exactly as before at runtime. You can switch them back to `FormBuilder` one at a time later, to get the new typed forms.

### Step 5: Upgrade third-party libraries for compatibility
`ngx-bootstrap@8` declares Angular `^13` as a peer dependency. `ngx-bootstrap@9.0.0` is the release built for Angular 14, so I upgraded it:
```bash
npm install ngx-bootstrap@^9.0.0
```
The app uses only `ModalModule`, `BsModalService` and `BsModalRef` from `ngx-bootstrap/modal`. Their API is the same in v9, so no code changes were needed. `bootstrap`, `rxjs`, `tslib` and `zone.js` were already compatible and stay as they were.

### Step 6: Fix compile errors from the upgrade
The first Angular 14 build failed with:
```
error TS2305: Module '"@angular/forms"' has no exported member 'AnyForUntypedForms'.
```
`src/app/catalog/components/cart/cart.component.ts` imported `AnyForUntypedForms`, an internal type that Angular 13 exported and Angular 14 removed. Nothing in the file used it (it was a leftover auto-import), so I **deleted the import line**. After that the build compiled.

### Step 7: Verify
| Check | Result |
|---|---|
| `ng build` (production) | ✅ Passes. Initial bundle 381.64 kB (v13: 379.56 kB) |
| `ng build --configuration development` | ✅ Passes |
| `ng version` | Angular 14.3.0, CLI 14.2.13 |
| `ng test --watch=false --browsers=ChromeHeadless` | 4 passed / 9 failed. See notes below |

---

## 3. Notes and follow-ups

1. **Unit tests:** The 9 failing specs are the default CLI scaffolds. Their `TestBed` is not given `HttpClientTestingModule`, `ReactiveFormsModule`, `ModalModule` or `RouterTestingModule`, so they fail with `No provider for HttpClient` / `No provider for UntypedFormBuilder`. `AppComponent › should render title` checks the original scaffold title. The migration did not touch any spec file, and on Angular 13 the same specs would fail with `No provider for FormBuilder`. Adding the test providers is a separate task.
2. **Compiler warning NG8107** in `add-category.component.html` line 57 (`modalRef?.hide()`): `modalRef` is declared `modalRef!: BsModalRef`, so the `?.` is unnecessary. This is a warning, not an error. It can be fixed by changing it to `modalRef.hide()`, or by declaring `modalRef?: BsModalRef`.
3. **Node.js version:** Angular 14 officially supports Node `^14.15.0 || ^16.10.0`. The machine used for this migration runs Node 22. The build and tests work, but the CLI prints an "unsupported Node version" warning. CI and hosting should use **Node 16** for an officially supported setup.
4. **Optional Angular 14 features now available:** standalone components (developer preview), the `inject()` function, typed forms, the `title` property on routes for page titles, and `ng completion` for CLI autocompletion.

---

## 4. Files changed

| File | Change |
|---|---|
| `package.json` | Angular 13 → 14, CLI/devkit 13 → 14, ngx-bootstrap 8 → 9, `~` → `^` |
| `package-lock.json` | Regenerated for the new dependency tree |
| `angular.json` | Removed deprecated `defaultProject` |
| `tsconfig.json` | `target` es2017 → es2020 |
| 5 form components (listed in Step 4) | `FormBuilder` → `UntypedFormBuilder` |
| `cart.component.ts` | Removed unused import `AnyForUntypedForms` (removed from Angular 14) |
| `ANGULAR_14_MIGRATION.md` | This document |

## 5. How to run
```bash
npm install
ng serve        # dev server
ng build        # production build
```
