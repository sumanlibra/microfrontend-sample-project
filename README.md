# Dashboard MFE — Module Federation

A complete microfrontend dashboard built with Webpack 5 Module Federation, React 18, and CSS Modules.

## Architecture

| App           | Port | Role   | Exposes       |
|---------------|------|--------|---------------|
| shell         | 3000 | Host   | —             |
| mfe-sidebar   | 3001 | Remote | `./Sidebar`   |
| mfe-analytics | 3002 | Remote | `./Analytics` |
| mfe-reports   | 3003 | Remote | `./Reports`   |

## Quick start

Open **4 terminal tabs** and run one command in each:

```bash
# Tab 1 — Sidebar remote (start remotes BEFORE shell)
cd mfe-sidebar && npm install && npm start

# Tab 2 — Analytics remote
cd mfe-analytics && npm install && npm start

# Tab 3 — Reports remote
cd mfe-reports && npm install && npm start

# Tab 4 — Shell host (start last)
cd shell && npm install && npm start
```

Open http://localhost:3000 to see the full dashboard.

Each MFE also runs standalone:
- Sidebar:   http://localhost:3001
- Analytics: http://localhost:3002
- Reports:   http://localhost:3003

## Features

- Collapsible sidebar with smooth animation
- Analytics page: stat cards, animated bar chart, line chart, top pages table
- Reports page: searchable/filterable/sortable data table, pagination, CSV export
- Error boundaries — if a remote is down, a friendly error shows instead of a crash
- CSS Modules — styles are fully scoped, zero conflicts between MFEs

## Common errors

| Error | Fix |
|-------|-----|
| "Shared module is not available for eager consumption" | `index.js` must ONLY contain `import('./bootstrap')` |
| Blank area where MFE should be | Start all 3 remotes before the shell |
| "name mismatch" | The `name` in each remote's webpack config must exactly match the key in shell's `remotes: {}` |
| CSS Modules not working | File must be named `.module.css`; import as `import styles from './File.module.css'` |

## Project structure

```
dashboard-mfe/
├── shell/                   # Host — port 3000
│   ├── src/
│   │   ├── index.js         # async boundary only
│   │   ├── bootstrap.jsx    # real entry point
│   │   ├── App.jsx          # layout + lazy remote loading
│   │   ├── App.module.css
│   │   └── ErrorBoundary.jsx
│   ├── public/index.html
│   ├── webpack.config.js
│   └── package.json
│
├── mfe-sidebar/             # Remote — port 3001
│   ├── src/
│   │   ├── index.js
│   │   ├── bootstrap.jsx
│   │   ├── Sidebar.jsx      # exposed component
│   │   └── Sidebar.module.css
│   ├── public/index.html
│   ├── webpack.config.js
│   └── package.json
│
├── mfe-analytics/           # Remote — port 3002
│   ├── src/
│   │   ├── index.js
│   │   ├── bootstrap.jsx
│   │   ├── Analytics.jsx    # exposed component
│   │   ├── StatCard.jsx
│   │   ├── BarChart.jsx
│   │   ├── LineChart.jsx
│   │   └── Analytics.module.css
│   ├── public/index.html
│   ├── webpack.config.js
│   └── package.json
│
└── mfe-reports/             # Remote — port 3003
    ├── src/
    │   ├── index.js
    │   ├── bootstrap.jsx
    │   ├── Reports.jsx      # exposed component
    │   └── Reports.module.css
    ├── public/index.html
    ├── webpack.config.js
    └── package.json
```
