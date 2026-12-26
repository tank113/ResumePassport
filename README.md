# ResumePassport

A browser-first MVP for converting an existing resume into a country-specific format without AI or LLM dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder with:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173`.

## Included

- Premium landing page with the core ResumePassport positioning.
- End-to-end flow: upload → country → review → template → download.
- Five country conventions represented in the UI: USA, UK, Germany, Canada and Australia.
- Three template choices: Minimal ATS, Modern Professional and Traditional International.
- Editable review form with a live resume preview.
- Browser-side Word-compatible export and print-to-PDF flow.
- Privacy and deterministic-processing messaging.

## Production next step

The interface is decoupled from parsing and document generation. A production deployment can connect the upload step to a FastAPI service using PyMuPDF/python-docx for deterministic extraction and python-docx/WeasyPrint for server-side DOCX/PDF generation. Validate file signatures, use random temporary IDs, avoid logging document contents and delete temporary files after processing.

