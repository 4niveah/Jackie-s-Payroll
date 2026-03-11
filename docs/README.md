# Jackie--Payroll
my best bud takes about 10 days doing payroll manually 
jacky-payroll-dashboard/
├─ backend/                       # Python or Node backend for processing payroll data
│  ├─ app.py or main.py           # main API/server script
│  ├─ requirements.txt            # Python dependencies
│  ├─ services/                   # service logic (calculations, API calls)
│  │  ├─ payroll_calculator.py
│  │  ├─ data_importer.py         # Google Sheets integration
│  └─ utils/
│     └─ constants.py             # constants like minimum guarantees, theme configs
│
├─ frontend/                       # React / Vue / Angular frontend
│  ├─ public/
│  │   └─ index.html
│  ├─ src/
│  │   ├─ components/
│  │   │   ├─ KPICard.jsx
│  │   │   ├─ StoreMap.jsx
│  │   │   ├─ SalespersonLeaderboard.jsx
│  │   │   ├─ CarProfitChart.jsx
│  │   │   └─ ManagerPayoutGauge.jsx
│  │   ├─ themes/                 # Theme configs & CSS files
│  │   │   ├─ strawberryShortcake.css
│  │   │   ├─ purpleLateNight.css
│  │   │   ├─ whyIsntThisWorking.css
│  │   │   ├─ beSerious.css
│  │   │   └─ ignition.css
│  │   ├─ services/               # frontend API calls
│  │   │   └─ api.js
│  │   ├─ App.jsx
│  │   └─ index.jsx
│  └─ package.json
│
├─ docker/                         # Docker setup if needed
│  ├─ Dockerfile
│  └─ docker-compose.yml
│
├─ data/                            # For testing / cached data
│  └─ sample_data.csv
│
├─ docs/                            # Documentation
│  └─ README.md
│
└─ .gitignore