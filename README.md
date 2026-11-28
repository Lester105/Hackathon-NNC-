<h1 align="center">🥗 NNC Hackathon — Malnutrition Monitoring System</h1>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python"></a>
  <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-2.x-000000?logo=flask&logoColor=white" alt="Flask"></a>
  <a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white" alt="SQLite"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript"></a>
  <img src="https://img.shields.io/badge/status-hackathon%20project-orange" alt="Status">
</p>

<p align="center">
  A data-driven web application built for the <b>National Nutrition Council (NNC) Hackathon</b>. This platform is designed to assist health workers and local government units in the early detection, tracking, and management of child malnutrition through automated WHO standard calculations and geographic data visualization.
</p>

## 📌 What It Does

- **Patient Management** – Register and manage child profiles, tracking their medical history and socio-economic factors.
- **WHO Z-Score Calculations** – Automatically calculates Weight-for-Age, Height-for-Age, and BMI-for-Age Z-scores based on WHO child growth standards.
- **Risk Classification** – Instantly flags individuals as Severe Acute Malnutrition (SAM), Moderate Acute Malnutrition (MAM), or Healthy.
- **Geospatial Hotspot Mapping** – Visualizes malnutrition data on an interactive map to help local authorities allocate resources effectively.
- **Analytics Dashboard** – Displays trend analysis and charts showing nutritional status across different barangays or regions.

## 🛠️ Tech Stack & Frameworks

| Layer | Tool / Framework |
|---|---|
| **Backend** | Python (Flask) |
| **Database** | SQLite (`database.db`) |
| **Frontend** | HTML5, Jinja2, Vanilla JavaScript |
| **Styling** | Custom CSS / Tailwind (depending on implementation) |
| **Data Viz** | Chart.js / Leaflet.js (for maps) |

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed. You will also need to install the required dependencies.

```bash
# 1. Clone the repository
git clone https://github.com/Lester105/Hackathon-NNC-.git
cd Hackathon-NNC-

# 2. Install dependencies
pip install -r requirements.txt

# 3. Initialize the database
# (If you have a schema or init script)
python init_db.py

# 4. Run the application
python app.py
```

Open `http://127.0.0.1:5000` in your browser to view the app.

## 📁 Project Structure

```text
├── app.py                # Main application entry point
├── requirements.txt      # Python dependencies
├── database.db           # SQLite database file
├── templates/            # HTML/Jinja2 templates
│   ├── base.html         # Layout template
│   ├── dashboard.html    # Analytics dashboard
│   └── patient_form.html # Patient data entry
└── static/               # CSS, JS, and images
    ├── css/
    └── js/               # Chart logic & map rendering
```

## 💡 Hackathon Context

This project was developed as a rapid prototype for the NNC Hackathon. The goal was to digitize the paper-based Operation Timbang (OPT) process and provide local health workers with a fast, reliable tool for identifying at-risk children. 

## 🤝 Acknowledgments

- **National Nutrition Council (NNC)** – For hosting the hackathon and providing the problem statement.
- **World Health Organization (WHO)** – For the open child growth standards and Z-score algorithms.
