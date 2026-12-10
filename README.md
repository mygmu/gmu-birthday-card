# GMU Birthday Card Letter (GitHub Pages)

Static page opened from the birthday email. No server is needed; the employee's name arrives in the link
(`index.html?n=Dr.%20Sara%20Ahmed`) and is shown with `textContent`, so nothing in the link can inject code.

## Publish
1. Create a repository, for example `gmu-birthday-card`, and upload everything in this folder.
2. Put the two logo files in `assets/` with exactly these names: `gmu-logo.png` and `thumbay-logo.png`
   (transparent PNG, about 180 px high). If a file is missing, the university name is shown as text instead.
3. Repository Settings > Pages > Build from branch `main`, folder `/ (root)`. Wait about a minute.
4. Copy the site address, for example `https://mygmu.github.io/gmu-birthday-card/`.
5. In the Birthday Google Sheet open `Settings`, find **Card Page URL** and paste the address
   (run menu "1. Initial setup" once if the row is not there yet).
6. Use "Send test email to me" and open the button in the email.

## Edit the wording
Change `config.js` and commit. The Sheet's Settings sheet controls the email; `config.js` controls this page.

## Preview
`https://<your-pages-address>/?n=Dr.%20Sara%20Ahmed`

## Note
Anyone who has the link can see the name in it. The page shows only a greeting; no other employee data is stored here.
Keep the repository public only if the HR team accepts that; GitHub Pages on a private repository needs a paid plan.
