# Sinking Funds Planner

A free single-page tool. The user adds funds (name, target, already saved, due date) and sees the amount still needed, months left, the monthly amount and the per-paycheck amount (weekly, every two weeks, twice a month, monthly), plus totals. It prints one page per fund (name, target, due date, monthly amount, dated deposit log) in A6, A5, A4 or US Letter.

- The planner is one file, `index.html` (inline CSS and JS, no external scripts). Every page loads the Outfit font from Google Fonts and a 1x1 hits.sh visit counter image; nothing else is fetched.
- Data stays in the browser (localStorage, guarded by try/catch). Nothing is sent anywhere.
- Money math is in integer cents. Monthly and per-paycheck amounts round UP to the cent. Months left are calendar months from this month to the due month, and per paycheck is ROUNDUP(monthly x 12 / paychecks a year): the same formulas as the paid tracker spreadsheet (Funds sheet H, I, J), so the free tool and the paid set give the same numbers. Due this month or past means the full amount is due now. Change both together or neither.
- `<!-- COMPANION_LINK -->` in `index.html` marks the link to the paid printable set (https://payhip.com/b/UkOBb). Live copy: https://pzmbyslm.github.io/sinking-funds-planner/ (public repo PzmBySlm/sinking-funds-planner: the .html pages, README.md, sitemap.xml and the IndexNow key file).

## Test

```
node test.js
```

The test reads the math block between `MATH-START` and `MATH-END` in `index.html` and checks 12 cases (rounding up, partial months, due this month, past due, saved at or above target, blank inputs, bad dates, all pay schedules, totals). Keep that block free of DOM code.

Manual check: open `index.html`, resize to 360 px and 1280 px, then use Print preview with each paper size.

## Host it free later

It is static, so any free static host works (Cloudflare Pages, GitHub Pages, Netlify). Upload the folder (or just `index.html`), set `index.html` as the root page, then replace the `#` in the companion link (the link stays hidden until the href is a real URL) and add a canonical URL. No build step and no server code.
