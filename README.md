#  AgroConnect

A farmer portal for crop, soil and irrigation planning, with saved reports and an analytics dashboard.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Flask](https://img.shields.io/badge/Flask-backend-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-336791)
![Plotly](https://img.shields.io/badge/Plotly.js-charts-3F4F75)

## Features

- **Crop, soil and irrigation tools** – enter field details and get recommendations
- **Live weather** – real-time data from the Open-Meteo API
- **Saved reports** – save, filter and delete past reports
- **Export** – download any report as Excel or PDF
- **Analytics dashboard** – four interactive Plotly charts built from your own data
- **Accounts** – sign up, log in, edit profile; forms autofill from your profile
- **Private data** – every user sees only their own records

## Tech Stack

| Layer | Tools |
|---|---|
| Backend | Flask, Flask-SQLAlchemy, Flask-Login |
| Database | PostgreSQL |
| Frontend | HTML, CSS, Vanilla JavaScript, Plotly.js |
| External API | Open-Meteo |

## Screenshots

> Add screenshots to a `screenshots/` folder and link them here.

| Dashboard | Report |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Report](screenshots/report.png) |

## Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL

### Setup

```bash
# 1. Clone
git clone https://github.com/dhruvi698/Agroconnect.git
cd Agroconnect

# 2. Virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Database

```bash
psql -U postgres -c "CREATE DATABASE agroconnect;"
```

### Environment

Create a `.env` file in the project root:

```env
SECRET_KEY=your-secret-key
DATABASE_URL=postgresql://postgres:your-password@localhost:5432/agroconnect
```

### Run

```bash
python app.py
```

Open http://127.0.0.1:5000

## Project Structure

```
Agroconnect/
├── app.py
├── models.py
├── requirements.txt
├── templates/
├── static/
│   ├── css/
│   └── js/
└── README.md
```

## How It Works

1. A user signs up and logs in.
2. They run a crop, soil or irrigation tool and save the result as a report.
3. Reports are stored in PostgreSQL, linked to that user.
4. The dashboard reads only that user's reports and draws the charts.
5. Any report can be exported to Excel or PDF.

## Roadmap

- [ ] Deployment (Render / Railway)
- [ ] Multi-language support
- [ ] Crop price trends

## Author

**Dhruvi** – B.Tech AIML, Nirma University
[GitHub](https://github.com/dhruvi698)

## License

Released for academic use. Add a `LICENSE` file if you want to open it up.
