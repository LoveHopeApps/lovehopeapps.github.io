# Love Hope website

Static site for GitHub Pages: home page with products and pricing (`index.html`), privacy policy (`privacy.html`), and terms with the refund and cancellation policy (`terms.html`). Stripe, ExtensionPay and the browser extension stores link to these pages.

Before publishing, replace every `REPLACE_` placeholder:

- `REPLACE_OWNER_NAME`, `REPLACE_ADDRESS`: UK law requires a sole trader using a business name to show their own name and an address where documents can be served

Check with: `grep -rn REPLACE_ *.html`

Publish: repository `LoveHopeApps/lovehopeapps.github.io`, served at https://lovehopeapps.github.io. Settings → Pages → Deploy from branch `main`, folder `/` (root).
