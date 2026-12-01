# 🔧 Automotive DTC Diagnostic Tool

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-multipage-red?logo=streamlit)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-local-blue?logo=postgresql)
![OCR](https://img.shields.io/badge/OCR-pytesseract-green)

## 📋 Project Description

A local Streamlit application that automates DTC (Diagnostic Trouble Code) extraction from RMA PDF forms via OCR, queries a local PostgreSQL database for code descriptions, and provides tools to manage and search DTCs across 33 automaker tables.

Built as a personal productivity tool for automotive diagnostics workflows, following professional Git and software development practices.

---

## ✨ Features

### 📄 Page 1 — PDF Form DTC Extractor
Paste a public PDF URL, and the app automatically:
- Extracts the automaker name from page 1 via OCR
- Extracts DTC codes from the Original Module and New Module fields
- Queries descriptions from the PostgreSQL database
- Displays results in a copyable output block
- Preserves results when navigating between pages (`st.session_state`)

![PDF Extractor](video/1_page.gif)

---

### ➕ Page 2 — Add DTC
Two independent sections:

**Single DTC** — manually add one code at a time:
- Select automaker, enter DTC code and description
- Validates if code already exists before inserting

**Bulk Import from PDF** — upload a PDF file containing multiple DTCs:
- OCR extracts all `CODE Description` pairs from the file
- Displays a reviewable table with a checkbox column to skip unwanted codes
- Inserts only unchecked codes into the database

**Delete DTC** — remove a code from a specific automaker table

![Add DTC](video/2_page.gif)

---

### 🔍 Page 3 — DTC Research
Search for a DTC code across all 33 automaker tables:
- Groups results by unique description
- Displays code + description in a copyable block
- Shows which tables the code was found in (separately, not copyable)

![DTC Research](video/3_page.gif)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.14 | Core language |
| Streamlit | Multipage web UI |
| pytesseract | OCR engine wrapper |
| Tesseract-OCR | OCR binary (must be installed on OS) |
| pdf2image + Poppler | PDF to image conversion |
| psycopg2 | PostgreSQL connection |
| PostgreSQL | Local DTC database (33 automaker tables) |
| python-dotenv | Environment variable management |
| pandas | DataFrame manipulation for bulk import |
| requests | PDF download from URL |
| Pillow | Image processing |

---

## ⚙️ Installation & Execution

### Prerequisites
- Python 3.10+
- PostgreSQL running locally
- [Tesseract-OCR](https://github.com/UB-Mannheim/tesseract/wiki) installed on Windows
- [Poppler for Windows](https://github.com/oschwartz10612/poppler-windows/releases/) installed and added to PATH

### Setup

```bash
# Clone the repository
git clone https://github.com/Dev-Smart-Cat/automotive-dtc-diagnostic-tool.git
cd automotive-dtc-diagnostic-tool

# Create and activate virtual environment
python -m venv .venv
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Variables
Create a `.env` file in the project root:
```
HOST_NAME=localhost
PORT_NUMBER=5432
DB_NAME=your_database
USER_NAME=your_user
PASSWORD=your_password
```

### Run
```bash
streamlit run app.py --server.port 8502
```

---

## 📁 Project Structure

```
automotive-dtc-diagnostic-tool/
│
├── app.py                    # Entry point — redirects to PDF Extractor page
├── utils.py                  # All business logic and DB functions
├── requirements.txt
├── .env                      # Not versioned — credentials
├── .gitignore
│
├── pages/
│   ├── 1_PDF_Extractor.py    # Page 1 — OCR extraction from PDF URL
│   ├── 2_Add_DTC.py          # Page 2 — Add, bulk import and delete DTCs
│   └── 3_DTC_Research.py     # Page 3 — Search DTC across all tables
│
├── notebooks/                # Not versioned — local testing only
│   ├── pdf-text-extract.ipynb
│   ├── add-dtcs.ipynb
│   └── dtc_search.ipynb
│
└── video/
    ├── 1_page.gif
    ├── 2_page.gif
    └── 3_page.gif
```

---

## 🗄️ Database Structure

Local PostgreSQL with 33 automaker-specific tables + 1 generic table.
Each table schema:

```sql
CREATE TABLE automaker_dtcs (
    id          SERIAL PRIMARY KEY,
    automaker   VARCHAR,
    code        VARCHAR,
    description TEXT
);
```

Supported automakers: Acura, Audi, BMW, Buick, Cadillac, Chevrolet, Chrysler, Dodge, Ford, Generic, Geo, GMC, Honda, Hyundai, Hummer, Infiniti, Isuzu, Jaguar, Jeep, Kia, Land Rover, Lexus, Mazda, Mercedes-Benz, Mini, Mitsubishi, Nissan, Oldsmobile, Pontiac, Saturn, Subaru, Toyota, Volkswagen.


## Create the Container from the Beginner

- Step 1: Create the docker file
- Create .dockerignore and ignore all files and folders the app does not use to run
Note: see .dockerignore from this project to see what must be ignored

- Step 2: run 
```bash
docker build -t automotive-tool:v1 .
docker run -p 8502:8502 automotive-tool:v1
```

- Step 3 Environment variables in containers
HOST_NAME=host.docker.internal -> points to the credentials to my machine
```bash
docker run -p 8502:8502 --env-file .env automotive-tool:v1
```
Note: make sure to encode PostgreSQL conn to UTF-8 (conn.set_client_encoding("UTF-8"))

- Step 4: docker-compose: docker-compose allow define and run multiple containers together as one unit.
The app and its database side by side, in an isolated network, with a single command.
```bash
docker-compose up --build -d
```

- Step 5: add to pg_hba_conf  
notepad: "C:\Program Files\PostgreSQL\17\data\postgresql.conf"
#listen_addresses = 'localhost'
Change it to:
listen_addresses = '*'

host    all             all             192.168.65.0/24         md5
host    all             all             172.17.0.0/16           md5
path: C:\Program Files\PostgreSQL\17\data\pg_hba.conf

Allow port 5432 through Windows Firewall
Run in PowerShell as Administrator:
New-NetFirewallRule -DisplayName "PostgreSQL Docker" -Direction Inbound -Protocol TCP -LocalPort 5432 -Action Allow

- Step 6: dump.dump is a snapshot of your entire local database — all tables, all data — packaged into a single file by pg_dump.
Note: the purpose: your local PostgreSQL has years of DTC data. The new PostgreSQL container starts completely empty. dump.dump is the bridge — you copy that snapshot into the container and restore it, so the container's PostgreSQL ends up with exactly the same data as your local database.

Export local database to a file:
```bash
& "C:\Program Files\PostgreSQL\17\bin\pg_dump.exe" -U postgres -d prescreen_diag_data_api -F c -f dump.dump
```

Copy the dump file into the container:
```bash
docker cp dump.dump dtc-form-automation-db-1:/dump.dump
```

Restore the data inside the container
```bash
docker exec dtc-form-automation-db-1 pg_restore -U postgres -d prescreen_diag_data_api -v /dump.dump
```

### Updating the application and the DATABASE

**DB Updating: **
**- Do not run the 3 next commands if the Database was not updated.**
**- Run the next 3 commands only and only if the database was updated.**

- Make the changes on the application and run the following commands:
Export local database to a file by running the following command ON
POWERSHELL:
```bash
& "C:\Program Files\PostgreSQL\17\bin\pg_dump.exe" -U postgres -d prescreen_diag_data_api -F c -f dump.dump
```

Copy the dump file into the container by running the following command ON
POWERSHELL:
```bash
docker cp dump.dump dtc-form-automation-db-1:/dump.dump
```

Restore the data inside the container by running the following command ON
POWERSHELL:
```bash
docker exec dtc-form-automation-db-1 pg_restore -U postgres -d prescreen_diag_data_api -v /dump.dump
```

**Keep requirements.txt as it is, NO CHANGES NEEDED.**
**Make sure utils.py has import psycopg as pg to run docker build -t...**
```bash
docker build -t automotive-tool:vNumber .
```

**List all the stopped and running containers**
```bash
docker ps -a
```

**Stop running containers before execute docker run -p...**
```bash
docker stop <old-app-container>
```

**Remove the old app container**
```bash
docker rm <old-app-container>
```

**HOST_NAME=host.docker.internal**: change the host name to **host.docker.internal** 
before run docker run -p ... command because it points to the credentials to my machine
**Make sure all containers are stopped before running docker run... command**
```bash
docker run -p 8502:8502 --env-file .env automotive-tool:v1
```

docker-compose: allows defining and run multiple containers together as one unit.
The app and its database side by side, in an isolated network, with a single command.
Return HOST_NAME=db
```bash
docker-compose up --build
```



