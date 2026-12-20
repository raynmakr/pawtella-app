# Inventory sync: Franpos → Pawtella → Shopify

The Toronto depot runs **Franpos** POS. Shopify is the online catalog. Rule: **every POS item exists
online**; the owner decides per SKU whether an item that is out of stock at the depot can still be
sold as a special order, or should be hidden.

| Concern | Source of truth |
|---|---|
| Depot stock quantities (`qty_on_hand`) | Franpos |
| Product content (title, images, description, online price) | Shopify |
| Sourcing decisions (`product_sourcing`) and online reservations | Pawtella DB |

Code: `lib/inventory/` (`source.js` adapters, `sync.js` logic), `api/inventory.js`, `api/cron/sync-inventory.js`,
`lib/admin/sourcing.js`, `scripts/franpos-bot/`.

## 0. Default mode: Franpos's native Shopify integration owns stock

Franpos ships a Shopify integration (*Corporate Account → Settings → Third-Party Orders → Shopify*) that sends
quantity-on-hand changes to Shopify and creates Shopify orders as Franpos tickets. When it is on, **Pawtella must
not write Shopify stock**, or the two would overwrite each other. That is the default:

- `INVENTORY_WRITE_SHOPIFY_STOCK` unset/false (default): Pawtella never sets Shopify quantities and never creates
  Shopify products. `/api/cron/sync-inventory` mirrors Shopify into `inventory_items` (`syncFromShopify`) and then
  applies only the owner's sourcing policy to existing products (inventory policy DENY/CONTINUE, `special-order`
  tag, `pawtella.lead_days` metafield, DRAFT for hidden). Items Franpos has but Shopify lacks are reported as
  `skippedNotInShopify`. Back-in-stock alerts fire from the `inventory_levels/update` webhook when available stock
  goes from 0 to positive.
- Keep the GitHub variable `FRANPOS_SYNC_ENABLED` unset so the export bot workflow stays off.
- `INVENTORY_WRITE_SHOPIFY_STOCK=true`: the old mode below (Franpos CSV/bot → Pawtella → Shopify quantities).

Recommended integration settings: Send QOH to Shopify **on**; Enable Receiving Orders **on**; Send Orders to Shopify
**off** (otherwise every in-store ticket becomes a Shopify order, hits our `orders/paid` webhook and earns Paw
Points/reserves stock as if it were online); Create Products in Franpos from Shopify **on**; Update Existing Products
in Franpos from Shopify **on** (Shopify owns content). Map the Franpos depot to the Shopify "Toronto Depot" location.
New products are created **in Shopify** with the same SKU as Franpos (Franpos only pushes products as Drafts, and only
when it sends orders).

## 1. Getting data out of Franpos (bot mode)

We could not find a public Franpos inventory API (Nov 2026). Three ways in, chosen with `INVENTORY_SOURCE`:

| `INVENTORY_SOURCE` | What it does |
|---|---|
| `csv` | Franpos back-office **CSV export**, uploaded to `POST /api/inventory/import` (manually, by the bot in section 2, or by a cloud-folder watcher in Phase 2). The cron only flushes pending Shopify pushes. |
| `franpos-api` | Stub. If Franpos grants API access, set `FRANPOS_API_URL` (+ `FRANPOS_API_KEY`); the endpoint must return a JSON array of `{ sku, barcode, name, category, brand, priceCents, costCents, qtyOnHand, updatedAt }` (snake_case accepted). Otherwise it throws "not configured". |
| `octopus-bridge` | Stub. If the owner licenses 24Seven Commerce **Octopus Bridge**, that middleware syncs Franpos → Shopify by itself. We then only *mirror* Shopify products tagged `franpos` (requires an admin product listing in `lib/shopify.js`; returns `[]` with a warning until then) and never write to Shopify. |
| `mock` (default in dev) | ~25 realistic items, a few at zero stock, one new SKU per day, deterministic by date. |

**Ask Franpos support** for (a) an inventory/stock API or webhook, or (b) a scheduled email/SFTP export of the
inventory report. Either removes the need for the browser bot. (Checked Dec 2026: Franpos still publishes no
merchant API; its "Developer" settings only cover a Magento module.)

**Franpos now has a native Shopify integration** (back office *Settings → Shopify Integration*; support article
"Franpos × Shopify Integration", Sept 2026): two-way inventory sync, two-way order sync and catalog syncing in near
real time. If it is switched on, it replaces this whole pipeline, but it must not run alongside it: both would write
Shopify quantities, and Franpos would also receive the online orders that our `qty_reserved_online` logic already
accounts for. Choose one. Note that Franpos sends new products to Shopify as *Draft*, only when they first sell
online, which does not meet the "every POS item exists online" rule by itself.

### Exporting manually from the back office

Sign in at <https://my.franpos.com> (the "Log In" link on franpos.com) → *Settings → Import/Export → Export*
(<https://my.franpos.com/Export>) → choose the **Product/Matrix Stock** export (Franpos support: "Export" and "How to
Zero Out Your Inventory"). Franpos exports CSV. Keep the default columns; our parser maps headers itself
(`SKU`, `Product Code` and `Stock Quantity` included).

### Accepted CSV columns

Header matching is case-insensitive and tolerant of spacing/punctuation. Known synonyms:

| Field | Accepted headers |
|---|---|
| SKU (required unless barcode) | `SKU`, `Item Number`, `Item No`, `Item #`, `Item ID`, `PLU`, `Product Code`, `Item Code`, `Code` |
| Barcode | `UPC`, `Barcode`, `Bar Code`, `EAN`, `UPC Code`, `UPC/EAN`, `GTIN`, `Product Code` (when a `SKU` column exists) |
| Name (required) | `Item Name`, `Name`, `Description`, `Item Description`, `Product Name`, `Product`, `Title`, `Item` |
| Category | `Category`, `Department`, `Dept`, `Product Category`, `Group`, `Item Group` |
| Brand | `Brand`, `Vendor`, `Manufacturer`, `Supplier` |
| Price | `Price`, `Retail Price`, `Retail`, `Sell Price`, `Selling Price`, `Unit Price`, `Sale Price`, `List Price` |
| Cost | `Cost`, `Unit Cost`, `Cost Price`, `Avg Cost`, `Average Cost`, `Purchase Price` |
| Quantity | `Qty`, `Quantity`, `Quantity On Hand`, `Qty On Hand`, `On Hand`, `In Stock`, `Stock`, `Stock Qty`, `Stock Quantity`, `Quantity In Stock`, `Qty In Stock`, `Current Stock`, `Inventory`, `Available`, `QOH` |
| Updated | `Last Updated`, `Updated`, `Updated At`, `Modified`, `Last Modified`, `Date Modified` |

Money accepts `$12.99`, `CAD 1,099.00`, `12,99`, `(3.50)`; blank quantity = 0; rows with no SKU use the barcode as
SKU; rows with neither, no name, an unparsable quantity or a duplicate SKU are reported as row errors and skipped.
A sample export is in `scripts/sample-franpos-inventory.csv` (30 rows, Franpos-style headers).

### Uploading

```bash
curl -X POST "$API_URL/api/inventory/import" \
  -H "Content-Type: text/csv" \
  -H "X-Import-Secret: $INVENTORY_IMPORT_SECRET" \
  -H "X-Filename: inventory-2026-11-08.csv" \
  --data-binary @inventory-2026-11-08.csv
```

JSON is accepted too: `Content-Type: application/json` with `{ "rows": [{ "sku", "name", "priceCents", "qtyOnHand", ... }] }`.
Add `?push=0` to import without pushing to Shopify. The response is `{ ok, imported: { rowCount, created, updated,
unchanged, wentOutOfStock[], backInStock[], newSkus[], errors[], importId, status }, pushed: { attempted, created,
updated, failed, errors[] } }`. `GET /api/inventory/status` (same header) returns the last import, counts
(items, outOfStock, notOnShopify, pendingPush, syncErrors, undecided, stale) and the latest Shopify errors.

`INVENTORY_IMPORT_SECRET` must be set in production (requests without it are rejected). In development with no
secret configured the endpoint is open.

Phase 2: a watcher on a shared cloud folder (Google Drive / Dropbox) so the owner can simply drop the export there.

## 2. Automated export bot (`scripts/franpos-bot/`)

Since Franpos has no API, `scripts/franpos-bot/export-inventory.mjs` is a Playwright script that logs into the
back office, exports the inventory report and posts the CSV to the import endpoint. Everything DOM-specific is in a
JSON config so it can be adjusted without code changes.

Env: `FRANPOS_USERNAME`, `FRANPOS_PASSWORD`, `FRANPOS_LOGIN_URL` (default `https://my.franpos.com/User/SignIn`),
`FRANPOS_EXPORT_CONFIG` (default `scripts/franpos-bot/config.example.json`), `API_URL`, `INVENTORY_IMPORT_SECRET`
(the last two only when posting, not with `--dry-run`). Missing values are all listed in one error.

Config (`config.example.json` targets the real back office; copy to `config.json`, which is git-ignored, to adjust):

- `login.usernameSelector / passwordSelector / submitSelector`: `#auth-email`, `#auth-password`, `#btnSignin`
  (read from the live sign-in page, Dec 2026).
- `login.successSelector` and/or `login.successUrlExcludes`: login is done when the selector appears or the URL no
  longer contains `/User/SignIn`.
- `login.challengeSelector`: the 2-step verification prompt (`#btnSendAuthCode`, `#btnSendMfaAuthCode`). If it
  shows, the bot stops at once with a clear message instead of timing out. `login.errorSelector` quotes any login
  error text.
- `report.url`: `https://my.franpos.com/Export`. `report.steps`: actions before exporting,
  `{ action: 'click'|'fill'|'select'|'check'|'waitFor'|'wait'|'goto', selector, value, ms, url }`. The default
  clicks "Product/Matrix Stock"; `select` accepts `value: { "label": "…" }` if the page uses a dropdown.
- `report.mode: "download"`: `report.downloadSelector` is clicked and the file download is saved. CSV only.
- `report.mode: "table"`: scrape `report.table.selector` into CSV; `report.table.columnMap` renames headers.

**Not yet confirmed:** what the Export page shows after "Product/Matrix Stock" is chosen (needs a signed-in run).
The first run with credentials should be a record run (below); adjust `report.steps` / `downloadSelector` from its
`elements-3-*.json` dumps if the export step fails.

Running locally:

```bash
# discover: headed browser, saves out/elements-*.json and out/step-*.png (screenshots: keep them private)
FRANPOS_USERNAME=… FRANPOS_PASSWORD=… node scripts/franpos-bot/export-inventory.mjs --record --dry-run

# export only (no upload)
FRANPOS_USERNAME=… FRANPOS_PASSWORD=… node scripts/franpos-bot/export-inventory.mjs --dry-run

# full run (what the schedule does)
API_URL=https://pawtella-app.vercel.app INVENTORY_IMPORT_SECRET=… FRANPOS_USERNAME=… FRANPOS_PASSWORD=… \
  node scripts/franpos-bot/export-inventory.mjs
```

The bot prints the import summary and exits non-zero on failure, writing `out/last-error.txt` (step, URL without
query string, stack) and, outside CI, `out/last-error.png`. `out/last-export.csv` is the last CSV it produced.
Element dumps never include what was typed into fields.

### GitHub Actions setup

`.github/workflows/franpos-inventory-sync.yml`. **The repository is public**: run logs and artifacts are readable by
anyone, so in CI the bot takes no screenshots (unless `FRANPOS_SCREENSHOTS=1`) and the workflow uploads only
`last-error.txt` and the `elements-*.json` link lists, never the CSV.

1. Give the bot its own Franpos staff login (read-only if Franpos allows) **with 2-step verification off**.
2. Pick a long random import secret and set it in two places with the same value:
   - Vercel → API project (`pawtella-app`) → Settings → Environment Variables → `INVENTORY_IMPORT_SECRET`
     (Production), then redeploy. Until then the API answers `401 INVENTORY_IMPORT_SECRET is not configured`.
   - GitHub → Settings → Secrets and variables → Actions → Repository secrets → `INVENTORY_IMPORT_SECRET`.
3. Repository secrets `FRANPOS_USERNAME`, `FRANPOS_PASSWORD`. Optional: `FRANPOS_LOGIN_URL` (defaults to the real
   sign-in page), `API_URL` (defaults to `https://pawtella-app.vercel.app`; a repository variable works too).
4. Actions → *Franpos inventory sync* → Run workflow with **record** ticked. It signs in, visits the export page and
   uploads the `franpos-bot-debug` artifact (link and button lists per page). Fix the config if needed.
5. Run again with **dry_run**: it should log `exported N rows`.
6. Run with neither box ticked: it should log `import ok: …`.
7. Turn on the hourly schedule: repository variable `FRANPOS_SYNC_ENABLED` = `true` (Settings → Secrets and
   variables → Actions → Variables). Without it, scheduled runs are skipped instead of failing every hour.

Alternative host: a **Railway cron service** running `node scripts/franpos-bot/export-inventory.mjs` from the same
repo (`npx playwright install --with-deps chromium` in the build step) if Actions minutes are a concern or the back
office blocks GitHub IP ranges. Keep its logs private.

Tests: `test/franpos-bot.test.js` runs the bot against a local fixture site.

## 3. What happens on import (`lib/inventory/sync.js`)

1. `importItems` upserts `inventory_items` by SKU (name, barcode, category, brand, price, cost, `qty_on_hand`,
   `last_seen_at`) inside one transaction and records an `inventory_imports` row.
2. Transitions: qty → 0 sets `went_out_of_stock_at`; 0 → >0 clears it and queues a `back_in_stock`
   notification for every `product_subscriptions` row on that SKU/handle (`notified_at` set once).
3. Items whose Shopify-relevant fields changed (or that are new, or whose sourcing decision changed) are flagged
   `shopify_synced_at = NULL` and pushed by `pushToShopify({ onlyChanged: true })`:
   - no `shopify_product_id` yet → `createProduct` (title, SKU, barcode, price, vendor = brand, tags
     `franpos`, `needs-review`, `category:<slug>`; status `ACTIVE`, or `DRAFT` when hidden) and the ids/handle are stored;
   - `setInventoryQuantity(inventoryItemId, SHOPIFY_DEPOT_LOCATION_ID, qty_on_hand − qty_reserved_online)`;
   - policy mapping (below); failures are stored in `shopify_sync_error` and retried on the next push.
4. `api/cron/sync-inventory.js` (every 30 min) runs `runSync()` for pull sources, or only the push for `csv`.

`needs-review` stays on auto-created products so the owner can add photos/description in Shopify and remove the tag.
Reviewing content happens in Shopify; we never overwrite titles after creation.

## 4. Policies and what customers see

Set per SKU in the admin sourcing screen (`/api/admin/sourcing`). Undecided SKUs behave as `stock_only`.

| Policy | Shopify | Customer sees at qty 0 |
|---|---|---|
| `stock_only` (default) | variant `inventoryPolicy: DENY` | **Sold out** – "Notify me" (back_in_stock) |
| `special_order` | `inventoryPolicy: CONTINUE`, tag `special-order`, metafield `pawtella.lead_days` | **Ships in N days** (special order; `leadDays`, default 7) |
| `hidden` | product status `DRAFT` | not visible online |

`getStockState(handle)` → `in_stock` (sellable qty > 0, "In stock at Toronto depot – pickup today") ·
`special_order` (+ `leadDays`) · `sold_out` · `unknown` (no inventory row, e.g. online-only products).
Sellable qty = `qty_on_hand − qty_reserved_online`.

Admin API (role admin): `GET /api/admin/sourcing?policy=undecided|stock_only|special_order|hidden|all&q=&all=1`
(queue = undecided SKUs + SKUs that went out of stock in the last 7 days, with `queueReason`),
`GET /api/admin/sourcing/:sku`, `PATCH /api/admin/sourcing/:sku { policy, supplier, leadDays, minOrderQty, notes }`
(re-pushes that item to Shopify immediately), `POST /api/admin/sourcing/bulk` with CSV
`sku,policy,supplier,lead_days` or `{ rows }`. The daily admin digest uses `discoveredSince()` / `outOfStockSince()`.

## 5. Reservations and the Shopify webhook

- `orders/paid` → `reserveForOrder(order, tx)`: `qty_reserved_online += quantity` per line-item SKU. The units are
  physically still at the depot (Franpos still counts them) but are spoken for, so the storefront and the pushed
  Shopify quantity exclude them.
- `orders/fulfilled` / picked up / cancelled → `releaseReservation(order, tx)`: `qty_reserved_online −= quantity`
  (never below 0). **`qty_on_hand` is never changed by us**: the depot rings the pickup through Franpos (or adjusts
  Franpos manually), and the next export carries the real count. Decrementing here too would double count.
- `inventory_levels/update` → `applyShopifyInventoryLevel(payload)`: when the location is the depot, Shopify's
  `available` is stored in `inventory_items.shopify_available` (+ `_at`) as a hint, so the depot can compare
  "Shopify thinks N are sellable" with the POS count between exports. It does not override Franpos.

## 6. Limitations

- **Franpos is not written back.** Online sales do not reduce Franpos stock automatically; until an API exists the
  depot must process pickups/deliveries through the POS (or import adjustments in Franpos). Between exports the
  POS count can be higher than the sellable quantity shown online; reservations cover that gap.
- Freshness equals export frequency (hourly with the bot). `GET /api/inventory/status` reports `stale` items not
  seen for 3 days; items missing from an export are **not** deleted or zeroed (an export may be partial).
- Only one depot location is modelled (`SHOPIFY_DEPOT_LOCATION_ID`).
- Product content is created once with a placeholder; photos and descriptions are managed in Shopify.
- The bot depends on the back-office DOM; a Franpos redesign means re-running `--record` and updating the config.

## 7. Octopus Bridge alternative

24Seven Commerce's Octopus Bridge is paid middleware that connects Franpos to Shopify (products, prices, stock,
and optionally orders back into the POS). If licensed: set `INVENTORY_SOURCE=octopus-bridge`, let the middleware own
product creation and quantities, and we only mirror Shopify's `franpos`-tagged products into `inventory_items` so
policies, reservations and the digest keep working (`pushToShopify` is skipped). It would also solve the
"write back to Franpos" limitation above. Compare its monthly cost against the free bot before deciding.

## Environment variables

`INVENTORY_WRITE_SHOPIFY_STOCK` (default false), `INVENTORY_SOURCE`, `INVENTORY_IMPORT_SECRET`, `FRANPOS_API_URL`, `FRANPOS_API_KEY`, `SHOPIFY_DEPOT_LOCATION_ID`
(server); `FRANPOS_LOGIN_URL`, `FRANPOS_USERNAME`, `FRANPOS_PASSWORD`, `FRANPOS_EXPORT_CONFIG`, `API_URL`,
`INVENTORY_IMPORT_SECRET` (bot).
