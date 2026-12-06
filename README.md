# Abdallah – Farmers Insurance Quality Check

A static browser-based dashboard for checking Farmers quote PDFs. PDF text is extracted in the browser with PDF.js; quote files are not uploaded to a server.

## Run locally
1. Open `index.html` in a modern browser while connected to the internet (PDF.js is loaded from cdnjs).
2. Select multiple Farmers quote PDFs or drag them into the upload area.
3. Expand a result row to review every pass, flag, and warning.
4. Export CSV reports with **Export All** or **Export Flagged**.

## Publish with GitHub Pages
1. Create a new GitHub repository for Abdallah.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the Pages URL GitHub provides.

## Validation rules implemented
- Effective date: must equal the browser's local processing date plus 7 calendar days.
- Auto / Auto + Home: bodily injury liability, property damage, UM/UIM bodily injury, and Personal Injury Protection Medical must be found.
- Vehicles newer than 2022: Full Coverage phrase, or both Comprehensive and Collision coverage evidence, must be found.
- Auto / Auto + Home deductibles: Comprehensive $1,000 and Collision $1,000.
- Roadside Assistance: flagged when nearby text indicates Included, Yes, Selected, Covered, or a dollar amount.
- Every PDF type: Discounts/Preferences must contain Accident free, Autopay, Good payer, Home or Condo, Paperless, Signal, and Welcome, with Included shown in that section.

## Important notes
- PDF text extraction depends on text being embedded in the PDF. Scanned/image-only PDFs need OCR; this version does not perform OCR.
- Farmers PDF wording and text order can vary. Before using this for production decisions, test it against representative Auto, Home, and bundled PDFs and tune any parsing patterns that don't match your forms.
- The deductible and vehicle-year rules are applied to Auto and Auto + Home quotes. The seven discounts and effective-date rule are applied to every PDF.
- This is a rule-based helper, not an insurer-approved underwriting system. Review flagged records and the source PDF before acting.
