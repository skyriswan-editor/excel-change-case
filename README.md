# Change Case – Excel Add-in

Modes: UPPERCASE, lowercase, Sentence case, Title Case, tOGGLE cASE (applies to selected cells; formulas are skipped).

## Run locally (Windows)
1. Install Node.js (https://nodejs.org).
2. In this folder: `npm run certs`  (trusts the localhost HTTPS certificate – click Yes)
3. `npm start`  (keep this window open; serves https://localhost:3000)

## Load in Excel (shared folder catalog)
1. Create a folder, e.g. `C:\AddinCatalog`, right-click > Properties > Sharing > Share. Copy the network path (\\PCNAME\AddinCatalog).
2. Copy `manifest.xml` into that folder.
3. Excel > File > Options > Trust Center > Trust Center Settings > Trusted Add-in Catalogs
   > paste the path in Catalog URL > Add catalog > tick "Show in Menu" > OK. Restart Excel.
4. Insert > My Add-ins > SHARED FOLDER > Change Case > Add.

A "Change Case" button appears on the Home tab.

## Publishing for everyone
Host the 3 folders/files (taskpane.html, assets/) on any HTTPS site (GitHub Pages, Azure, Netlify),
replace every `https://localhost:3000` in manifest.xml with your URL, then submit to AppSource
or deploy via Microsoft 365 admin center > Integrated apps.
