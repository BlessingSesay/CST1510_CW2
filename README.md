<div align="center">

# Data App

**A Python and Streamlit web application that allows users to securely access, explore, analyse and manage COVID-19 statistics from different countries/continents.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video]([https://link-to-video](https://drive.google.com/file/d/1xqLsqBDFdKfrcONuMRHlnmfneFuXa0bU/view?usp=sharing)) 

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About

This project is a data-driven web application developed using Python and Streamlit. It provides a secure login system and allows authenticated users to explore, analyse and manage COVID-19 statistics.

The application uses data retrieved from the disease.sh COVID-19 API. The dataset contains information about countries, continents, confirmed cases, deaths and population. It could be useful to statisticians, analysts, epidemidologists, and other technical/data-related professionals in the health industry.

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – full CRUD using parameterised queries
- **Data page** – filters, metrics and charts built with Streamlit
- **Record management** - add, remove, update existing records

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.14.7 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |

## Getting Started

**Prerequisites:** Python 3.14.7 and Git.

```bash
git clone https://github.com/BlessingSesay/CST1510_CW2
cd CST1510_CW2
python -m venv .venv
source .venv\Scripts\Activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
python -m streamlit run main.py # to run the application
```

### Configuration

API keys are stored in `.streamlit/secrets.toml`. **Never commit this file.**

```toml
```

## Usage

1. **Register** a new account and **log in**.
2. Open the **Data** page to explore, filter and chart the data.
3. Add, edit or delete records.
4. Navigate the Dashboard, filter records and analyse visualisation.
5. Log out when not in use.

<img src="screenshot-login.png" alt="Login page" width="400">

## Project Structure

```text
CST1510_CW2/
├── main.py              # Streamlit entry point (login / home)
├── pages/
│   ├── 1_Data.py        # Displays, searches and sorts COVID-19 records
│   ├── 2_Dashboard.py   # Displays data metrics, charts and filters
│   └── 3_Manage.py      # Allows users to add, edit and delete records
├── app_model/
│   ├── __init__.py      # 
│   ├── db.py            # Database connection
│   ├── schema.py        # Table definitions and structure
│   ├── session.py       # Manages login sessions and page access
│   ├── users.py         # User registration and login
│   └── records.py       # CRUD functions for records
├── DATA/
│   └── raw.csv          # Stores the retrieved COVID-19 dataset
├── auth.py              # Contains the original user authentication functions
├── fetch_data.py        # Downloads data from the source
├── load_data.py         # Cleans data and loads it into SQLite
├── .gitignore           # Excludes local and and sensitive files from GitHub
└── README.md            # Project documentation and setup instructions
```

## Security

- Passwords are hashed and salted with **bcrypt**; plain-text passwords are never stored.
- All SQL uses **parameterised queries** to prevent SQL injection.
- API keys are kept in `.streamlit/secrets.toml`, which is listed in `.gitignore`.
- Protected pages check `st.session_state` and redirect logged-out users to the login page.

## Author

**Blessing Sesay** · M01142934 · [GitHub](https://github.com/BlessingSesay)
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** *https://disease.sh/v3/covid-19/countries*
- **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html),  [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/)
- **Generative AI:** *To help with solving bugs and explain tasks clearer.*
