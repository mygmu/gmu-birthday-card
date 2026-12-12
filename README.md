# GMU Birthday Card Letter (GitHub Pages)

Static site: the card letter page plus the logos and the email banner. No server is needed.

## Contents
- `index.html`: the animated card letter. The employee's name arrives in the link (`?n=Dr.%20Sara%20Ahmed`) and is shown as plain text.
- `config.js`: wording of the letter and signature. Edit and commit to change it.
- `assets/gmu-logo.png`, `assets/thumbay-logo.png`, `assets/birthday-banner-festive.gif`, `-floral.gif`, `-maroon.gif`: used by the page and downloaded by the Google Sheet script for the email.

## Publish
1. Create a repository (for example `gmu-birthday-card`) and upload all files.
2. Settings > Pages > Build from branch `main`, folder `/ (root)`.
3. Paste the resulting address into the Sheet's `Settings` sheet, row **Card Page URL**.

## Preview
`https://<your-pages-address>/?n=Dr.%20Sara%20Ahmed`

## Templates
The card page switches design with the link: `?n=<name>&t=festive|floral|maroon`. The Google Sheet adds this automatically from its dropdown. Without `t` the page uses the Festive design.

## Replace a logo or the banner
Upload a new file with the same name into `assets/`. Keep logos as transparent PNG about 110 px high and the banner under 800 KB.

## Birthday music
The card page plays a soft music-box "Happy Birthday" tune (generated in the browser, no audio file needed). Phones only allow sound after a tap, so it starts on the first touch, and a "Play music" button (bottom-right) toggles it.

## Card background
The card page shows a faint grey GMU building watermark behind the message. For the GitHub site, upload `assets/gmu-building-watermark.png`. (The Apps Script card has it embedded.)
