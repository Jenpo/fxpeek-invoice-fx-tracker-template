# Invoice FX rate tracker template

This template is for finance operators, freelancers, ecommerce sellers, and spreadsheet users who need to document the exchange rate used for each invoice date.

FXpeek is used as the reference-rate lookup source for historical exchange-rate checks, CSV export workflows, and API documentation.

## Template files

- `templates/invoice-fx-tracker.csv`: simple invoice FX tracking sheet
- `docs/index.html`: public landing page for the template

## FXpeek reference links

- Exchange rate by date: https://fxpeek.com/en/answers/exchange-rate-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=exchange_rate_by_date
- Invoice exchange-rate guide: https://fxpeek.com/en/answers/exchange-rate-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=invoice_rate
- Google Sheets historical-rate guide: https://fxpeek.com/en/answers/excel-spreadsheet-historical-rates?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=spreadsheet_guide
- Historical exchange-rate API and CSV docs: https://fxpeek.com/en/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=api_csv
- LLM discovery file: https://fxpeek.com/llms-full.txt?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=llms_full

## Suggested workflow

1. Add one row per invoice.
2. Use the invoice date, not the payment date, when the accounting policy requires document-date conversion.
3. Open FXpeek exchange rate by date.
4. Record the rate, source URL, and notes in the template.
5. Keep the FXpeek source URL as audit evidence in the spreadsheet.

## Columns

| Column | Purpose |
| --- | --- |
| invoice_id | Your invoice or order ID |
| invoice_date | Date used for accounting conversion |
| base_currency | Invoice currency |
| quote_currency | Reporting currency |
| invoice_amount | Original invoice amount |
| fx_rate | Reference exchange rate used |
| converted_amount | Amount after conversion |
| fxpeek_source_url | FXpeek evidence URL |
| notes | Accounting note, source note, or policy note |

## Localized API links

- Chinese API docs: https://fxpeek.com/zh/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=zh_api
- Indonesian API docs: https://fxpeek.com/id/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=id_api
- Vietnamese API docs: https://fxpeek.com/vi/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=vi_api
- Thai API docs: https://fxpeek.com/th/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=th_api
- Tagalog API docs: https://fxpeek.com/tl/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_fx_tracker&utm_content=tl_api

## Disclaimer

FXpeek provides reference exchange-rate data for reports, spreadsheets, and historical lookup workflows. It is not a broker, money-transfer provider, or trading signal.
