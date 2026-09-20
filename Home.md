# InfogennieAI Wiki

InfogennieAI is an AI-inspired, business-intelligence style data-analytics platform: upload a data
file and turn it into interactive charts in the browser. Built from scratch by Lavesh Paryani during
a startup internship.

Live demo: https://infogennie-ai-seven.vercel.app/

> Proprietary project - published for portfolio and evaluation only. See the
> [LICENSE](https://github.com/laveshparyani/InfogennieAI/blob/main/LICENSE).

## Tech stack

- **Frontend (the app):** React (Create React App), React Router, Tailwind CSS, Plotly (charts),
  Papa Parse (CSV), SheetJS/xlsx (Excel). Deployed on Vercel.
- **Backend (optional reference):** Django REST Framework + pandas + Plotly, kept in `backend/` as a
  reference implementation. The deployed app does not require it.

## How graph generation works

Everything runs client-side, so no server is needed:

1. Open **Features > Graph Generation**.
2. Upload a `CSV`, `XLSX`, or `JSON` file (files are parsed in the browser and never uploaded).
3. Pick a chart type (line, bar, pie, scatter, area, bubble, radar, polar, doughnut).
4. Click **Generate Graph** - the app detects numeric/categorical columns, builds a Plotly figure,
   and renders it interactively.

Sample data lives in `datasources/` (columns: `Date`, `Sales`, `Quantity`, `Category`).

## Project structure

```
src/                     React app (deployed to Vercel)
  pages/                 Home, Features, Pricing, About, Contact, Login, Register, ...
  components/GraphGenerator/  file upload, client-side chart building, Plotly renderer
  components/Navbar.js
datasources/             sample CSV / XLSX / JSON
backend/                 optional Django REST API (reference)
```

## Running locally

```bash
npm install
npm start        # http://localhost:3000
```

The project is a Create React App; CI builds treat ESLint warnings as errors, so keep
`npm run build` warning-free.

## Contributing and security

This is a proprietary project (no external contributions/redistribution). Bug reports are welcome via
[issues](https://github.com/laveshparyani/InfogennieAI/issues); report vulnerabilities privately per
[SECURITY](https://github.com/laveshparyani/InfogennieAI/blob/main/.github/SECURITY.md).
