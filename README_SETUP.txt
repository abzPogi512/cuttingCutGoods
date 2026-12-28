CUT GOODS INVENTORY SYSTEM — BARCODE SCANNING EDITION
======================================================

WHAT CHANGED
------------
- Added live camera scanning for standard 1D linear/strip/vertical barcodes.
- The decoded barcode text is treated exactly like the autonumber and searched
  in the Product Master autonumber column.
- Supports common 1D formats through ZXing's multi-format reader (including
  Code 128, Code 39, EAN, UPC, ITF and Codabar, subject to camera/image quality).
- Kept manual autonumber entry, manual product entry, inventory count, line,
  remarks, duplicate protection and auditor records.
- The Google Sheets schema and Apps Script API are unchanged.

IMPORTANT BARCODE SETUP
-----------------------
The barcode's encoded value must match the corresponding "autonumber" value
in Product Master. The app does not currently add a separate barcode column.
If the barcode contains a different value from autonumber, it will not match
unless you make those values the same.

CAMERA REQUIREMENTS
-------------------
1. Open the app through its HTTPS Netlify URL (camera access generally requires
   HTTPS; localhost is also allowed for local testing).
2. Allow camera permission in the browser.
3. Click "Scan with Camera" and point the camera at the full vertical barcode.
4. Once detected, the app automatically looks up the scanned value as autonumber.
5. If no camera is available, connect a USB/Bluetooth barcode scanner and scan
   into the autonumber field; press Enter or click Find.

FILES
-----
- index.html: page layout and ZXing browser library reference.
- app.js: camera scanning, lookup, saving and records logic.
- styles.css: responsive interface and camera preview styling.
- Code.gs: Google Apps Script backend (same schema/API as previous version).
- netlify.toml: Netlify publish/function configuration.
- netlify/functions/api.js: secure server-side proxy from the app to Google Apps Script.

GOOGLE SHEETS SETUP
-------------------
Use the existing spreadsheet and Product Master sheet. Required Product Master
headers:
autonumber, jonumber, style, bundle number, quantity, size, color, unit, conumber

Inventory transaction headers:
timestamp, sessionID, scannedBy, auditor, autonumber, jonumber, style,
bundle number, master quantity, actual quantity, size, color, unit,
conumber, category, line, remarks

The provided Code.gs remains compatible; no new sheet columns are required.

DEPLOYMENT
----------
1. Replace the frontend files in your Netlify site with the files in this package.
2. The ZIP includes netlify/functions/api.js. Keep this folder structure when uploading.
3. In Netlify Site configuration > Environment variables, add GAS_WEB_APP_URL with your deployed Apps Script /exec URL.
4. Keep your existing Apps Script deployment. No backend change is required.
5. Deploy the site over HTTPS and test with a known barcode whose value exactly
   matches an autonumber in Product Master.

TROUBLESHOOTING
---------------
- Camera button fails: use HTTPS, allow camera permission, and close other apps
  using the camera.
- Scanner library fails to load: check internet access; the ZXing browser library
  is loaded from unpkg CDN.
- Barcode detected but product not found: check that the decoded text exactly
  matches Product Master.autonumber, including leading zeroes and spaces.
- For best results, keep the barcode in focus, avoid glare, and show the entire
  bar pattern in the camera preview.


BARCODE SCANNER LIBRARY FIX
---------------------------
This build loads ZXing from the published UMD entry point and automatically
tries jsDelivr if unpkg fails. If you already deployed an earlier ZIP, replace
the site files with this revised build and trigger a fresh Netlify deploy.
