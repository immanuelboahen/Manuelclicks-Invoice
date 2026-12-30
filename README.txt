MANUELCLICKS INVOICE APP — CONTRACTS UPDATE

Files in this folder:
- index.html: updated app with a Contracts section
- Manuelclicks_Fillable_Wedding_Contract.pdf: the 11-page PDF template used by the Contracts section

HOW TO UPDATE YOUR EXISTING GITHUB REPOSITORY
1. Download and unzip this package.
2. Open your repository: https://github.com/immanuelboahen/Manuelclicks-Invoice
3. Replace the existing index.html with the index.html in this package.
4. Upload Manuelclicks_Fillable_Wedding_Contract.pdf to the repository's top/root folder (same folder as index.html).
5. Commit the changes.
6. Open the deployed app and refresh it. If an old version still appears, hard-refresh or clear that site's cached files only after exporting a JSON backup.

IMPORTANT
- Do not delete or replace your other repository files (logo, manifest, service worker, icons, etc.).
- The app's existing localStorage database key is unchanged. Existing client, invoice, package and payment records remain in the same browser profile.
- Export a JSON backup from Settings before updating, as a precaution.
- The app uses pdf-lib from a CDN to fill the PDF, so an internet connection is required when generating a contract.
- Generated contracts are downloaded as PDFs. Saved contract records store the booking details so you can regenerate the PDF later.
- This is a static browser app; records are not automatically synced between devices.
