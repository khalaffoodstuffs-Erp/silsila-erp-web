# Silsila ERP Web Deployment

This repository contains the GitHub Pages deployment workflow only. The actual application source remains in the private repository:

- Source: https://github.com/khalaffoodstuffs-Erp/silsila-erp
- Branch: `mobile/flutter-app`
- Web app is built from `mobile/` and published to GitHub Pages.

## One-time setup

1. Create a GitHub fine-grained personal access token for the private source repository `silsila-erp`.
2. Grant it **Contents: Read-only** access (plus repository metadata, which GitHub requires).
3. In this repository, open **Settings → Secrets and variables → Actions → New repository secret**.
4. Set the secret name to `SOURCE_REPO_TOKEN` and paste the token value. Never put the token in a commit or chat.
5. Open **Actions → Deploy Silsila ERP Web → Run workflow**.

The workflow checks out the private source, builds Flutter Web with the correct Pages base path, and deploys the compiled site. The private source repository is not copied into this public repository.

## Latest interface update

The dashboard now uses a responsive Arabic RTL ERP shell with a persistent desktop sidebar, mobile navigation drawer, activity switcher, structured module cards, and explicit labels for modules still under development.

Dashboard update: executive overview with right-side main navigation and left-side notifications and quick access panels.


Official application shell: responsive Arabic RTL dashboard with the original Silsila logo, right-side navigation, central executive overview, and left-side alerts and quick actions.


## Latest application source validation

The private Flutter source now includes the Arabic employee directory route and the web platform entrypoint. The source workflow validates Flutter analysis, widget tests, and a production web build before the Pages workflow publishes the app.

Web app URL: https://khalaffoodstuffs-erp.github.io/silsila-erp-web/

The deployment workflow checks out the current `mobile/flutter-app` branch at build time. A successful Pages workflow confirms deployment; it does not by itself certify that every ERP module is production-ready.


## Latest official sign-in and brand release

- The sign-in screen now includes a visible **معاينة كزائر** entry.
- Guest mode is a read-only product tour with no live business data or write actions.
- The guest entry and preview are built from the private source branch `mobile/flutter-app`; publication follows Flutter analysis and a production web build.


Admin onboarding now includes a dedicated primary-admin setup notice and stronger password guidance.


## Guest admin-style preview

Guest mode now opens a responsive admin-style demo workspace with all major ERP modules and their navigation entries. Sample records and dashboard metrics are illustrative only; actions remain local to the preview and do not grant authenticated privileges or write to Supabase. The Pages workflow builds from the latest `mobile/flutter-app` source branch.

Navigation fix: desktop sidebar selection keeps the guest workspace open; mobile selections close the drawer without exiting guest mode.


## Admin workspace routing fix (2026-12-04)

Platform administrators with no activity membership are now sent to the activity selector and can create their first workspace. Once the activity is created, the ERP workspace opens with its navigation menu. A single existing membership is selected automatically for platform admins as well.


## Policies Center preview (2026-12-04)

The private Flutter source now includes a full Arabic RTL Policies Center with 12 policy domains: general, accounting, finance, purchasing, sales, inventory, coding and numbering, visual identity, HR, logistics, permissions and approvals, and notifications/integrations. The coding section includes inheritance controls, generated-code previews, and per-entity editable prefixes, digit lengths, and parent-inheritance switches for master data and transaction documents. All controls are local preview state only; no policy is written to Supabase or applied to operational transactions until the owner approves the design and requests database integration.


## ERP visual workspaces update

The Flutter source now routes every currently unfinished ERP menu item to a reusable, responsive Arabic RTL module workspace with overview metrics, a searchable register, status filters, local draft forms, analytics previews, and module settings. The workspace is intentionally design-only: sample records and edits remain in local screen state and are not written to Supabase. The existing operational screens remain connected as before.


Latest source refinement: module-specific visual data-entry forms now expose contextual fields for sales and purchasing documents, products and barcode data, inventory, employee files, fleet and trips, finance vouchers, and customer/supplier CRM records. These forms remain preview-only and do not write to the database.


Expanded ERP navigation includes dedicated credit and risk management, document management and electronic archive, governance and internal audit, and a reporting and analytics center. Every new menu entry opens the reusable contextual workspace with preview forms, registers, status filters, metrics, and settings; no database writes are enabled.


New visual workflow capabilities in the module workspace: open record details, inspect illustrative document line items and totals, preview print actions, and move local demo records through draft, review, approval, and posting states. Sample records can retain preview-only status overrides during the current screen session. No real accounting, stock, or database transaction is generated.


The latest module detail dialog has balanced Dart syntax and includes document lines, illustrative totals, status display, and preview-only workflow actions. This remains a visual prototype pending Flutter CI and web deployment verification.


Further module expansion adds branch and territory management, customer price lists and trade promotions, batch/expiry and quality controls, fleet maintenance and fuel, treasury and bank reconciliation, Egyptian VAT/e-invoice workspaces, and budgets/cost centers. All newly added menu entries open the shared Arabic RTL visual workspace. Each workspace now has overview, records, workflow, analytics, audit trail, and settings tabs.


## Dedicated invoice editor preview

The private Flutter source now includes dedicated sales and purchase invoice preview screens with editable line items, unit quantities, unit prices, discount and VAT calculations, document status preview, and print-preview layout. All edits are local demonstration state only; no invoice is posted to Supabase until database integration is explicitly approved.


Deployment trigger: invoice editor numeric calculation compatibility refinement from the current private source branch.


## Inventory management preview workspace

A dedicated RTL inventory design workspace is available in the Flutter source: inventory KPIs, low-stock alerts, searchable EAN/barcode catalog, item creation and local editing, stock receipt/issue/transfer/return/adjustment dialogs, warehouse selection, movement history, and stock-count session preview. All inventory changes are in-memory demonstration state and are not persisted to Supabase.


Inventory workspace source revision: f70bb0ad5fd3e5364d7515639a26ee386280cfb8.


## Customer, supplier and treasury preview workspaces

The Flutter source now includes dedicated RTL workspaces for customer credit/CRM and supplier relationships, including searchable party directories, credit limits, aging summaries, account statement previews and local receipt/payment vouchers. A treasury and banks dashboard includes cash/bank balances, receipt/payment/transfer preview dialogs and a local movement list. These are demonstration-only in-memory screens and do not write to Supabase.


## Human resources preview workspace

Added a dedicated RTL HR workspace for employee directory, attendance status, salary summaries, leave requests and local employee creation. It is demonstration-only and does not persist HR data.


## Executive dashboard visual refinement

The latest Flutter source revision adds a richer responsive executive dashboard section with operational readiness indicators for documents, inventory, customer accounts and distribution. It clearly distinguishes unconfigured operational data from live metrics and avoids presenting fabricated balances. Navigation now also recognizes the dedicated inventory, customer-credit, supplier, treasury and HR preview routes as active destinations. Source revision: b974ab0770854f0f2207e4cd529d90c3a00a106c.


## Crystal Galaxy interface direction

The latest Flutter source introduces a Crystal Galaxy visual direction for the Silsila ERP shell: deep-space violet gradients in the application bar and navigation, luminous orange accents, softly tinted lavender workspace canvas, translucent crystal-style module surfaces, refined borders and layered glow shadows. The executive dashboard hero and module cards are updated while keeping the Arabic RTL layout and existing navigation behavior. Source commits: d4f4b1e6d3e82fa4b456aa43d3486f848bd9e6fe and aefa4dd671c1e5605c88c0c96d737385ca9104c8.


## Workspace syntax repair

The latest source update corrected the Dart widget-list and treasury dialog syntax in the HR, inventory, customer/supplier, and treasury preview workspaces. The source CI workflow is being rechecked before this Pages deployment is considered verified.


<!-- CI refresh: workspace syntax repairs committed on 2026-12-04. -->


## Latest source refresh

The deployment workflow checks out the Flutter application from `khalaffoodstuffs-Erp/silsila-erp` on `mobile/flutter-app`. Latest UI refinement: official Silsila branding is now used in the guest workspace header and navigation (`dae508306e717074380a0e6f499a84ad7fe8941f`).


Executive dashboard refinement: `fb7a2a1d3359dd59afef6ebb03fba2fa74b37ee6`.


Module workspace refinement: `52b4ff44ece3cf23bf199d651802e6072a3e0be1`.


Module-specific demo records: `71e1eb6d1e2b427107350476ace2bca46cc3d958`.


## Source refresh — 2026-12-06

The Pages deployment is being refreshed from the latest private `mobile/flutter-app` branch. This includes the current guest admin-style preview and recent web-session recovery refinements. Guest actions remain demonstration-only and do not grant platform-admin authorization or write operational data.


Latest source fixes: repaired the executive dashboard widget syntax and module workspace metric column references on 2026-12-06. This deployment run validates the corrected source branch before publishing.


## Complete guest navigation parity — 2026-12-06

Guest preview navigation now mirrors all 23 admin ERP menu modules plus the platform overview (24 areas total), including branches and territories, commercial pricing, quality and expiry, fleet maintenance, treasury, Egyptian tax/e-invoicing, budgets, credit risk, document archive, governance/audit, and reporting. The guest-preview widget test now asserts the expanded module count and key specialist modules. All guest workspaces remain isolated local demonstration state.


Guest module parity source commit: `2be2ea05da23e77fdb587a8d90111fdca62e1553`. This release candidate contains the full 24-area guest navigation and expanded preview navigation tests. Publish only after the Flutter analysis and web build steps pass.

## Release quality gate

GitHub Pages publishing runs Flutter static analysis, the Flutter test suite (excluding only the generated starter sample), and the production Web build before deployment. Android APK generation and its test suite run in a parallel job; a failed test blocks the corresponding artifact.

Latest release gate refresh: the guest-navigation widget test now scrolls through the lazily built sidebar entries before validating the full module set.

Guest navigation test refinement: the maintained widget test now targets the keyed guest sidebar directly and traverses its lazy module list before asserting navigation parity.

Guest sidebar test now scrolls back to the first navigation groups before opening the inventory workspace, covering both directions of the menu.


## Validation refresh (2026-12-10)

The source branch received a lifecycle fix for preview form controllers so dialog teardown completes before disposal. This commit triggers a fresh end-to-end Flutter analysis, widget-test, Web release, Android APK, and GitHub Pages validation against the current private source branch.


## Fixed-assets workflow and input validation — 2026-12-10

The private Flutter source now routes **اقتناء أصل** and **صيانة ونقل الأصول** to the activity-scoped fixed-assets register, preserving owner-only write access. The existing register supports adding/editing acquisition data, asset status and location; it does not yet provide a separate maintenance-event or asset-transfer ledger.

Fixed-asset form validation now rejects negative acquisition/salvage values, requires a positive useful life for straight-line depreciation, and validates actual calendar dates in strict `YYYY-MM-DD` format. A dedicated test file covers valid leap dates and malformed/impossible dates.

Source commits: `3d8e899faef4a90e57d467b68e3a7019f3cb8c5d`, `575a7a6121b8a6445642611fe6211180e87b55c5`, `d31743924cd3cee8483578b67b2d255ede4f3779`, `5c166426557fa12ed6eb51f17e363a5699f06710`.

This deployment is a fresh validation request for the latest private `mobile/flutter-app` branch. Publish only if Flutter analysis, all tests, Web release build, and Android APK build pass.

## Follow-up source correction — 2026-12-10

The date validator implementation was consolidated to a single top-level helper and its duplicate trailing fragment was removed. The latest source head is `6b71e92805dbd679c2a465d01290a038b635de1b`; this commit supersedes the failed validation attempt against the preceding intermediate source revision.

Run Flutter analysis and the full test suite again before creating any replacement Web or Android artifacts.

## General Settings navigation update — 2026-12-10

The private Flutter source branch `mobile/flutter-app` now places **إعدادات عامة** first in the main navigation. Under **بيانات أساسية**, the order is: **لوحة التحكم، بيانات الشركة، بيانات الفروع، بيانات جغرافية، المناطق والمدن، خطوط السير، مناطق التغطية، مناطق العملاء، بيانات الأنشطة**. The standalone dashboard shortcut and duplicate branch/geography menu entries were removed from their previous groups. This deployment is built from the latest private source branch and must pass Flutter analysis, tests, and the production Web build before GitHub Pages is updated.

## General settings navigation cleanup (2026-12-10)

- Geographic master data is centralized under **إعدادات عامة → بيانات أساسية**; the duplicate customer-area shortcut was removed from the CRM menu.
- Switching activities resets the sidebar expansion to **إعدادات عامة**, matching the first primary menu.
- Deployment always builds the latest `mobile/flutter-app` source branch after Flutter analysis and tests.


Latest source update: activity policy settings now load from and save to Supabase per activity.

Source update: activity policy entry points and geographic relationships have been completed.

## Master data form reliability — 2026-12-10

The company, branch, geography, route and coverage-area registers now handle failed related-list lookups with an Arabic error message instead of allowing an uncaught dialog exception. The asynchronous register reload also exits safely if its screen has already been disposed. Source commit: 455962b01cbc173422095ec341544b6f6f2e082a.

## Inventory screen hardening — 2026-12-10

The live inventory screen now safely ignores reload attempts after disposal and independently checks owner permissions inside stock-write handlers, rather than relying only on hiding action controls. Source commit: 84b8cab10a6366904022f932d5a4d27d951e24ed.


## Fixed-assets register improvements — 2026-12-10

The activity-scoped fixed-assets register now includes status filters for all, active, maintenance, and disposed assets, plus live counts for each status and a total acquisition-cost indicator. The total is an aggregate of recorded acquisition costs, not a depreciation or net-book-value calculation.

Automated tests cover the status counts and acquisition-cost aggregation in addition to strict date validation. Source commits: `26294cf1bc1c5d764c7dbb7df0ae9fa9b746a629`, `de7a80585ccc66c8e7f8aa7d56d57f6312f5642a`.

Re-run Flutter analysis, all tests, production Web build, and Android APK build against the latest private source branch before treating this change as released.

## Fixed-asset audit trail and complete edit projection — 2026-12-10

Fixed-asset creation and update now attempt to write an `audit_events` record with the activity, authenticated actor, asset ID, operation, and a compact set of changed fields. If the audit insert is rejected, the asset save remains successful and the user receives a warning rather than a false success message.

The fixed-asset register projection now also loads `salvage_value`, `depreciation_method`, and `notes`, ensuring those existing values are populated when an asset is edited. The database already has `audit_events` with activity/actor/entity/action/details fields and an actor-or-owner SELECT policy plus actor INSERT policy; no schema migration was added.

Latest source commits: `d7729b08d2a59bd689db10b1c89dce4b4298555d`, `dcb5d6f6d61320daae6a647d5a393a44a88418d6`.

Run Flutter analysis, tests, Web release build, and Android APK build against the latest private branch before publishing.

## Per-asset audit history — 2026-12-10

The fixed-assets register now provides a read-only history sheet per asset, backed by existing `audit_events` records. It displays creation/update operations, timestamps, and changed fields. The asset editor now loads all existing depreciation and notes fields, so editing an asset no longer leaves those fields blank because they were omitted from the read projection.

Latest source commits: `981c2431ed8a2e7e672d56b04c691b88a5cd2253`, `ab2675ab26bb0957f4647ebc6ce3b551436d33d9`.

Validate the latest branch with Flutter analyze, the full Flutter test suite, production Web build, and Android APK build.

## Treasury module connected to live accounting data — 2026-12-10

The cash/bank workspace no longer uses hard-coded demo balances or sample transactions. It now loads active cash and bank accounts from the activity's asset accounts in `finance_accounts`, computes signed balances from posted `finance_journal_lines` using each account's normal balance, and lists recent posted movements. It links to the existing real journal-entry workflow and general ledger. The dashboard explicitly warns that figures exclude unrecorded opening balances and unposted movements.

Unit tests cover debit-normal, credit-normal, and malformed/missing journal amounts. Source commits: `deff3bb2e1b6f24c6825bdf544a3909c43c40de5`, `057247d78666140b30e72ab9bcbcba62684470ed`, `34cb2560d70bef33cd59302707534735ccd0d921`, `6e5377b920791234e02b37146dce1662754073c6`.

Run Flutter analysis, the full test suite, Web release build, and Android APK build against the latest private source branch before publishing.

## Treasury routing and guest isolation follow-up — 2026-12-10

All authenticated treasury entry points now pass the selected activity ID and owner-management flag into the live-data treasury workspace. Guest exploration intentionally stays inside the demo workspace and does not fabricate an activity ID or access live financial records. A duplicate customer-area switch case was removed so the geographic master-data route remains the single owner of that label.

Source commits: `5be80c45dfc83e144de6f85aac810e38069d28c1`, `5e54415fa927030a40fbd755c8e678c4f2a68686`.

Validate latest Flutter analysis, full tests, Web build, and Android APK before release.