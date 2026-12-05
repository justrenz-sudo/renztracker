GEONWOO FINANCE — INSTALLABLE PWA

FILES
- index.html: the app
- manifest.webmanifest: install metadata
- service-worker.js: offline app shell
- icon-192.png / icon-512.png: install icons
- icon.svg: browser icon

IMPORTANT
1. PWA installation and service-worker offline support require HTTPS (or localhost). Opening index.html directly from Downloads will let you preview it, but will not enable full PWA installation/offline caching.
2. Publish the contents of this folder to a static HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages.
3. Open the published HTTPS URL in Chrome on Android, then use the browser menu > Install app / Add to Home screen.
4. Records are saved in browser localStorage on that device. They do not automatically sync between phones or browsers. Export JSON backups regularly.
5. Clearing Chrome site data can erase app records. Keep backups.

FEATURES
- Expense and income transactions with date, category and notes
- Actual allowance received log with flexible frequency (weekly, every two weeks, monthly, irregular)
- Weekly spending limit and remaining budget
- Weekly daily breakdown, reports by week/month/all time
- Category totals, transaction history
- JSON backup/restore and CSV export
- Offline app shell after first visit online
