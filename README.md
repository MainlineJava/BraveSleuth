\# BraveSleuth



BraveSleuth is a one-time enrichment pipeline to find email addresses for ~10,000 contacts using the Brave Search API (Application Programming Interface).  



\## Inputs

\- Excel `.xlsx` with headers like: `Owner 1`, `Owner 2`, `Is corp?`, ...



\## Outputs

\- Excel `.xlsx` (preferred) or `.csv` fallback with columns:

&nbsp; `input\_id, name, candidate\_email, score, source\_url, snippet`



\## Rules (short)

\- Use `Owner 1` then fallback to `Owner 2`

\- Skip names with "trust" or where `Is corp?` is TRUE

\- Up to 5 Brave API queries per person; stop after finding 2 valid emails

\- Filter generic prefixes (e.g., `info@`, `support@`) and blacklisted domains

\- Resume on failure via checkpoints

\- Full logging and sanity checks



\## Structure

src/bravesleuth/ # Python package (pipeline modules)

data/input/ # input spreadsheets

data/output/ # results spreadsheets

data/checkpoints/ # resume files

logs/ # progress \& error logs





\## Config

\- Secrets in `.env` (e.g., `BRAVE\_API\_KEY`)

\- Non-secrets in `src/bravesleuth/config.py`



