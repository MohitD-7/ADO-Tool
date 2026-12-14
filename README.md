# VirtualOps SKU Manager

A modular Streamlit replacement for the legacy Excel/VBA SKU processing workbook.

## Documentation

Developer docs live in [docs/](docs/). Start with
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and read
[docs/GOTCHAS.md](docs/GOTCHAS.md) before changing any page.

## Run Locally

```powershell
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Current Workflow

1. Upload an Excel queue with `Item No`, `Title`, and `Mfg Item`.
2. Process each SKU through focused pages:
   - Queue
   - General
   - Description
   - Features
   - Specs
   - Highlights
   - Preview & Export
   - Reference Data
3. Export the processed details in the VBA-style row format.

## AI Spec Autofill

The Specs tab can use OpenAI to fill blank V5 values from pasted product/spec source text.

Configure the API key outside the codebase:

```powershell
$env:OPENAI_API_KEY="your-api-key"
$env:OPENAI_MODEL="gpt-6.1-terra"
streamlit run streamlit_app.py
```

You can also set `openai_api_key` in Streamlit secrets. `OPENAI_MODEL` is optional and defaults to `gpt-6.1-terra`.

## Notes

This first version stores app data in Streamlit session state. For deployment with multiple users, replace the session store with a persistent backend such as Supabase, Google Sheets, Airtable, or a database.
