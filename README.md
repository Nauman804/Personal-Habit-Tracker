Personal Habit Tracker — README

📌 Overview
Personal Habit Tracker is a full-stack web application built with Flask and SQLite that helps you build and maintain daily habits. It features a clean dashboard, real-time check-ins, analytics charts, streak tracking, and AI-style coaching insights.

✨ Features

✅ Daily Check-ins — Mark habits done with one click, notes auto-save instantly
🔥 Streak Tracking — Tracks consecutive perfect days across all habits
📊 Analytics Dashboard — Daily success rate, streak history, and monthly progress charts
🗓️ Calendar Heatmap — Visual overview of last 140 days of activity
💡 Insights & Coaching — Smart tips based on your weekly performance
📁 Export — Download your data as CSV or PDF
🌙 Dark UI — Modern dark interface built with Tailwind CSS


🛠️ Tech Stack
LayerTechnologyBackendPython, FlaskDatabaseSQLite via Flask-SQLAlchemyFrontendJinja2 Templates, Tailwind CSSChartsChart.jsPDF ExportReportLab

🚀 Getting Started
1. Clone the repository
bashgit clone https://github.com/YOUR_USERNAME/Personal_Habit_Tracker.git
cd Personal_Habit_Tracker
2. Install dependencies
bashpip install -r requirements.txt
3. Run the app
bashpython app.py
4. Open in browser
http://127.0.0.1:5000

📁 Project Structure
Personal_Habit_Tracker/
├── app.py                  # Main Flask app & all routes
├── config.py               # App configuration
├── extensions.py           # SQLAlchemy instance
├── requirements.txt        # Python dependencies
├── models/
│   ├── habit.py            # Habit model
│   └── habit_entry.py      # HabitEntry model
├── analytics/
│   ├── streak_analyzer.py
│   ├── success_rate_analyzer.py
│   └── monthly_report.py
├── templates/
│   ├── base.html
│   ├── index.html          # Dashboard
│   ├── history.html
│   ├── analytics.html
│   └── insights.html
├── static/
│   ├── css/tailwind.css
│   └── js/main.js
├── data/                   # SQLite database (auto-created)
└── logs/                   # App logs (auto-created)

📦 Requirements
Flask>=3.0.0
Flask-SQLAlchemy>=3.1.1
SQLAlchemy>=2.0.0
reportlab>=4.0.0

📤 API Endpoints
MethodEndpointDescriptionGET/DashboardGET/historyAll past check-insGET/analyticsAnalytics pageGET/insightsCoaching insightsPOST/api/checkinSave a check-inGET/api/analytics/summaryAnalytics JSON dataGET/export/csvExport data as CSVGET/export/pdfExport report as PDF

🙌 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

📄 License
This project is open source and available under the MIT License.
