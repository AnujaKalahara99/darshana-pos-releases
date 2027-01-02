# Darshana Paint House POS — Software Releases

Official Windows desktop releases for **Darshana Paint House POS**.

Updates are downloaded, verified, and installed automatically inside the POS app under **Settings → System, Logs & Updates**.

---

## What's New in v0.9.43

### Patches
- Fixed thermal receipts clipping on the right edge of 80mm printers by aligning print page/body width to the 72mm printable head (`69mm` left-aligned on print) and keeping the 4-column item values safely within margins even at larger receipt text sizes.

---

## Previous Releases

### v0.9.42

#### Patches
- Fixed default selling price rounding drift in Billing by billing at the exact default selling price to the cent (while still displaying MRP, equivalent discount %, and applying the automatic 3% Card Fee rule accurately).

### v0.9.41

#### Features
- Added optional **Default Selling Price** on inventory items that automatically calculates and pre-fills the needed discount % in Billing (editable anytime in Inventory or on the bill, plus CSV import/export and Owner Live visibility).
- Added configurable **Receipt Text Size** (`11px`–`16px`, defaulting to a larger, clearer `14px`) under **Settings → POS & Printer**, with matching **Test Print** output.
- Added ready-to-import Duco automotive retail price list (`data/duco-inventory.csv`).

#### Patches
- Allowed discounts above an item's Max Discount % in Billing with clear inline warnings, checkout confirmation, and owner audit logging instead of blocking the sale.
- Replaced the two-box Credit Customer filter and dropdown in Billing with a single searchable Credit Customer picker, and removed the unused optional bill remark field.

### v0.9.40

#### Features
- Added per-product selling units (`pcs`, `kg`, `g`, `L`, `ml`, `m`, `ft`, `in`, `roll`, `box`, `bag`, `sheet`, `pair`, `set`, plus custom units) with fractional quantities for measured hardware items and quick sub-unit entry in Billing (`kg↔g`, `L↔ml`, `m↔cm`, `ft↔in`).
- Added live item name auto-suggestions while adding or editing inventory items, showing existing similar products with quick **Edit** and **Copy** actions.
- Added automatic End-of-Day compressed SQLite cloud snapshots to private Supabase Storage (`pos-backups`) daily at 8:30 PM SLST and on app close, with manual upload and snapshot history in Settings.

#### Patches
- Updated 80mm thermal receipts, CSV import/export, GRN stock-in, EOD/EOM reports, and Owner Live dashboard to display fractional quantities and units consistently.

### v0.9.32

#### Features
- Added custom Darshana Paint House app icons for the Windows POS installer, desktop shortcut, taskbar, and Owner Live mobile Home Screen.
- Added a structured "What's New" section inside POS Software Updates showing new features and patches for both pending updates and the installed version.
- Upgraded the Owner Live dashboard with interactive date range selection, period-over-period comparison charts, dual-line KPI sparklines, and top tinted shade insights.

#### Patches
- Improved release notes delivery so every update clearly lists user-facing changes without technical clutter.

### v0.9.31

#### Patches
- Fixed an issue where the in-app updater could fail to match installer files during download.
- Kept invoice, credit bill, and payment receipt numbering safely aligned after pulling data from the cloud.

### v0.9.2

#### Features
- Added developer-only error log controls to resolve and reopen diagnostics remotely.
- Added a clean payment mix pie chart for Cash, Card, and Credit breakdowns.

#### Patches
- Improved billing reliability, cloud sync safety, and security across desktop POS and Owner Live.

### v0.9.1

#### Features
- Displayed the live POS version number in the top title bar for quick reference.
- Launched the live Owner Dashboard with real-time sales, inventory, and credit visibility.

#### Patches
- Streamlined mobile layouts and aligned low-stock and tinting display rules with the shop POS.

### v0.9.0

#### Features
- Added secure in-app software updates with automatic pre-install database backups.
- Added expanded Fluent display themes and accent color options.
- Added automatic error logging to help diagnose shop PC issues quickly.
