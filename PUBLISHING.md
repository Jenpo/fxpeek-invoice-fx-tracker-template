# Publishing

```bash
gh repo create Jenpo/fxpeek-invoice-fx-tracker-template --public --description "Invoice FX rate tracker template with FXpeek exchange-rate-by-date and API links."
git init
git add README.md docs/index.html templates/invoice-fx-tracker.csv LICENSE PUBLISHING.md
git commit -m "Publish invoice FX tracker template"
git branch -M main
git remote add origin git@github.com:Jenpo/fxpeek-invoice-fx-tracker-template.git
git push -u origin main
gh api repos/Jenpo/fxpeek-invoice-fx-tracker-template/pages -X POST -f 'source[branch]=main' -f 'source[path]=/docs'
```
