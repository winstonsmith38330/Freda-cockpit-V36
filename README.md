# Freda Ops Cockpit — Beta 0.2.36

Beta 0.2.36 is a **clean full package**. It should replace the full GitHub repo contents, not be copied as a partial patch.

This release keeps the V31/V33 POS and product rules, while focusing on the issues seen in the mixed V32/V33 deployment:

- Render was still serving V32 while some GitHub folders showed V33.
- Web folder did not update consistently.
- Uber online sync warnings repeated too many times.
- WhatsApp upload returned a generic `Upload failed` instead of parser diagnostics.

## What is included

- Full `server/` tree.
- Full `web/` tree.
- Full `docs/` tree.
- `scripts/` and smoke test.
- Import folders and current embedded baseline data.
- Immutable project/rules markdown documents under `docs/`.

## Non-regression guardrails

- POS live sync from reporting.site remains primary.
- Uploaded POS files are fallback only.
- Browser/Playwright POS sync remains available and primary for UI sync buttons.
- Freda must use app buttons, not browser console commands.
- Selected date must be the visible selected date.
- WTD starts Monday.
- 4-week benchmark means same weekday over the last 4 weeks.
- Ball production stays around 30% to 35% unless Freda explicitly changes the target.
- Penrith Vanilla Slice and Strawberry Nutella / Strawberry Nutella Cream are protected.
- Caramel / Caramel Iced is protected across stores.
- Uber should move online and not depend on Excel workbook long term.
- Square remains pending until access is provided.

## Render settings

```text
Root Directory: server
Build Command: npm install && npx playwright install chromium
Start Command: node server.js
Health Check Path: /health
```

Do not use `node server.js` as the build command.

## Deploy method

1. Extract this ZIP locally.
2. Replace the full contents of the GitHub repo with the extracted contents.
3. Commit and push.
4. Clear Render build cache and redeploy.
5. Confirm `/health` shows `0.2.36`.

## Expected health response

```json
"version": "0.2.36"
```

## Main fixes in V34

### Clean full package

The package is built as a full repo replacement so server, web and docs stay aligned. This avoids the previous mixed state where Render was serving V32 and GitHub had only partial V33 updates.

### Uber

Uber online sync remains the active direction. Workbook fallback remains disabled by default. V34 de-duplicates warning/error messages and adds more useful diagnostics for cases where Uber Manager loads but does not expose trusted selected-date values.

### WhatsApp

WhatsApp ZIP/text parsing is more robust. V34 reads nested chat text files, skips media files, supports UTF-8 and UTF-16 exports, and returns diagnostic details instead of a generic failure.

### Product / priority logic

V33 product alias fixes are retained:

- Penrith Vanilla Slice protected.
- Penrith Strawberry Nutella / Strawberry Nutella Cream protected and not collapsed into generic Nutella.
- Caramel / Caramel Iced protected across stores.
- Product missing warnings remain conservative and should not fire unless product-level production data is loaded.

## Still pending

- Uber live values still depend on fresh Uber Manager cookies and correct store IDs/names.
- Square/Frieda's Pies requires Square access.
- WhatsApp photo OCR remains staged; current parser handles text exports.
