# NEXORA ONE

A mobile-friendly, browser-first business management workspace for small businesses. Built with vanilla HTML, CSS and JavaScript so it runs without a build step or external packages.

## Run it

Open `index.html` in a modern browser, or serve this folder from a local web server. The first run invites you to create an account. You can also register another account from the sign-in screen.

## First-version features

- Account registration and sign-in on this browser
- Business workspaces with switching and adding businesses
- Dashboard metrics, revenue chart, recent activity and quick actions
- Customer directory with search and CSV export
- Sales with customer, date, paid/pending status and CSV export
- Expense tracking with categories and CSV export
- Inventory with quantities, low-stock indicators and CSV export
- Financial report summary, expense breakdown and CSV download
- Responsive desktop, tablet and Android-friendly mobile layouts
- Data persists in browser local storage

## Important data and security note

This is a functional first version for local evaluation, not a production multi-user service. Account records and business data live in the current browser's local storage; they do not sync across devices and are not backed up. Passwords are hashed in-browser, but this is not a substitute for server-side authentication, access controls, or secure production storage. Do not enter sensitive customer or financial information. A production deployment should add a secure API, database, server-side authentication, authorization, backups, and tenant isolation.

## Structure

- `index.html` — app shell and navigation
- `styles.css` — visual system and responsive layouts
- `app.js` — browser-side auth, local data, CRUD, reports and export
