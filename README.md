# StudentHub – Interactive Student Productivity Dashboard

StudentHub is a modern, responsive, SaaS-inspired student productivity dashboard built with **HTML5**, **CSS3**, **Vanilla JavaScript (ES Modules)**, and **static JSON (`data/data.json`)** for the Yuva Junior Frontend Developer Internship assignment.

## Features

- **Dashboard Overview**: Dynamic KPI cards for Total Study Hours, Completed Tasks, Pending Tasks, and Overall Productivity loaded from `data/data.json` and updated live as tasks are completed.
- **Academic Performance Visualizations**: Three interactive, keyboard-accessible custom SVG charts:
  - **Weekly Study Hours** (daily bar chart with a configurable daily target line)
  - **Subject-wise Performance** (horizontal percentage bars with grade tooltips)
  - **Monthly Productivity Trends** (smooth area/line chart with a `Productivity %` / `Study Hours` toggle)
- **Interactive Task Management**: Search by task or subject, filter by completion status (`All`, `Pending`, `Completed`) and priority (`High`, `Medium`, `Low`), sort by due date or priority, and mark tasks completed via checkbox or status pill.
- **Recent Study Activity Timeline**: Chronological feed of study sessions, subjects, categories, and durations.
- **Dynamic Subject Progress Bars**: Accessible `progressbar` indicators tracking module completion across all enrolled courses.
- **Multi-View Sidebar & Mobile Drawer**: Working navigation across `Dashboard`, `My Tasks`, `Academic Progress`, `Study Analytics`, and `Settings`, collapsing into an accessible mobile drawer on smaller screens.
- **Settings & Theme Persistence**: Light and Dark mode, adjustable daily study goal, compact table density, hide-completed default, and reduced-motion preference persisted in `localStorage`.
- **Resilient Data Fetching**: Displays loading skeletons while fetching `data/data.json` and a clear error alert with a Retry button if fetching fails.

## Technologies Used

- **HTML5** (Semantic landmarks, ARIA attributes, skip navigation)
- **CSS3** (CSS Custom Properties, Grid, Flexbox, responsive media queries)
- **Vanilla JavaScript** (ES6+ Modules, Fetch API, `localStorage`, DOM manipulation)
- **JSON** (`data/data.json` static dataset)
- **Google Fonts** (`Plus Jakarta Sans` and `JetBrains Mono`)
- **SVG** (Custom inline UI icons and vector charts)

## Folder Structure

```text
StudentHub/
├── index.html
├── README.md
├── assets/
│   └── icons/
│       └── logo.svg
├── css/
│   └── style.css
├── data/
│   └── data.json
├── documentation/
│   └── Project_Report.md
└── js/
    ├── app.js
    ├── charts.js
    ├── dashboard.js
    └── tasks.js
```

## Installation Instructions

1. Download or extract the project folder (`StudentHub/`) to your computer.
2. No `npm install`, build step, or backend server is required.

## How to Run Using VS Code Live Server

> **Important:** Because the app loads `data/data.json` via `fetch()` and uses ES Modules (`<script type="module">`), it must be served over HTTP rather than opened directly via `file://`.

1. Open **Visual Studio Code**.
2. Go to **File → Open Folder...** and select the `StudentHub` folder.
3. Install the **Live Server** extension by Ritwick Dey (if not already installed).
4. Open `index.html`, then click **Go Live** in the bottom-right status bar (or right-click `index.html` and select **Open with Live Server**).
5. Your browser will open `http://127.0.0.1:5500/index.html` (or an available port) with the live dashboard.

*Alternative CLI option:* Run `python -m http.server 5500` inside `StudentHub/` and visit `http://127.0.0.1:5500/`.

## Testing Instructions

1. **Data Loading & KPIs**: Confirm `Total Study Hours (146.5h)`, `Completed Tasks (6)`, `Pending Tasks (4)`, and `Overall Productivity (86%)` load from `data/data.json` with zero console errors.
2. **Charts**: Hover or `Tab`-focus bars and data points across all three charts to verify tooltips, and toggle `Productivity %` / `Study Hours` on the monthly trend chart.
3. **Tasks**: Search `"Web"`, filter by `Pending` + `High`, sort by `Due Date (Latest)`, click `Reset Filters`, and toggle a task checkbox to confirm KPI counts update immediately.
4. **Theme & Settings Persistence**: Toggle Dark Mode in the top bar (or `Settings`), refresh the page, and confirm Dark Mode remains active. Adjust the Daily Study Target slider in `Settings` and verify the Weekly Study Hours chart target line updates.
5. **Responsive & Mobile Drawer**: Resize the browser to `375px` width (or use DevTools Device Toolbar) and confirm zero horizontal overflow (`scrollWidth <= innerWidth`), stacked task cards, and working mobile menu open/close.
6. **Error Recovery**: Temporarily rename `data/data.json` or block the request in DevTools Network tab, click `Refresh`, verify the error alert appears, then restore it and click `Retry Loading Data`.
