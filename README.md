<div align="center">

<img
  src="static/logo.png"
  alt="Houses of Worship Database Web Application"
  width="100%"
/>

# Houses of Worship Database Web Application

**A full-stack web application for managing and exploring Houses of Worship data.**

[Features](#features) •
[Technologies](#technologies-used) •
[Architecture](#system-architecture) •
[Installation](#installation) •
[Usage](#example-usage) •
[Deployment](#azure-deployment) •
[Customization](#customizing-for-your-own-how-database) •
[FAQ](#frequently-asked-questions)

</div>

> [!NOTE]
> This project was designed for Washtenaw County, Michigan. Other organizations can adapt the code to create their own Houses of Worship databases for research, sustainability programs, or community outreach.

## Overview

This application allows organizations to collect, store, edit, and explore information about congregations through an easy-to-use web interface.

The system includes:

- Congregation, contact, and facility records
- Solar-potential and climate-work tracking
- Case studies with cloud-hosted images
- A searchable contact directory
- Comma-separated values (CSV) bulk imports
- User authentication and role-based access control

## Table of Contents

- [Features](#features)
  - [Congregation Management](#congregation-management)
  - [Case Studies](#case-studies)
  - [Contact Directory](#contact-directory)
  - [CSV Bulk Import](#csv-bulk-import)
  - [Authentication System](#authentication-system)
- [Technologies Used](#technologies-used)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Azure Deployment](#azure-deployment)
- [Creating the First Admin](#creating-the-first-admin)
- [Example Usage](#example-usage)
- [Customizing for Your Own HOW Database](#customizing-for-your-own-how-database)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Author](#author)

## Features

### Congregation Management

Users can add, edit, view, and delete detailed congregation information, including:

- Name
- Address
- Municipal entity
- Denomination
- Contact information
- Website
- Solar Faithful membership status

The application stores building characteristics such as:

- Facility size
- Building age
- Heating, ventilation, and air conditioning (HVAC) systems
- Estimated electric bill
- Building additions

It also tracks sustainability initiatives, including:

- Solar potential
- Climate work
- Case studies

### Case Studies

Case studies can be created for congregations. Images can be uploaded and displayed using cloud image hosting.


### Contact Directory

A searchable directory allows users to filter congregations by:

- Municipal entity
- Denomination
- Solar Faithful membership status

### CSV Bulk Import

Large datasets can be uploaded as CSV files and automatically inserted into the database.

Supported imports include:

- Congregations
- Facilities
- Building additions
- Solar potential
- Climate work

View the required formats in the [CSV import templates](https://docs.google.com/spreadsheets/d/13jgp2n4W6qgdXEbd4O1hvG1iYwRxBdnyfIwHcsIU0Mc/edit?usp=sharing).

CSV imports run as background threads so the website remains responsive during large uploads.

### Authentication System

The site includes a secure login system with:

- Password hashing
- Role-based access control
- Administrator approval for new users

#### User Roles

| Role | Permissions |
| --- | --- |
| **Admin** | Manage users, approve registrations, and manage database records |
| **User** | Add and edit congregation data |

## Technologies Used

### Backend

- Python
- Flask
- PostgreSQL

### Frontend

- HTML
- CSS
- Jinja templates

### Cloud Services

- Microsoft Azure App Service — web application hosting
- Azure Database for PostgreSQL flexible server — PostgreSQL database hosting
- [Cloudinary](https://cloudinary.com/) — image hosting for case studies
- GitHub Actions — automated builds and deployment to Azure

## System Architecture
### Login and Access Control
```mermaid
flowchart TB
    USER["User"]

    ACCOUNT["Account<br/>Login, signup, logout"]
    VIEW["View data"]
    CHECK{"Logged in?"}

    LOGIN["Return to login"]
    ACTION{"Requested action"}

    ADD["Add records"]
    EDIT["Edit or delete records"]
    ROLE{"Admin?"}

    DENIED["Access denied"]
    ADMIN["Manage users"]

    DATA[("Congregation data")]
    USERS[("User accounts")]

    USER --> ACCOUNT
    USER --> VIEW
    USER --> CHECK

    ACCOUNT -->|Successful login| CHECK
    VIEW --> DATA

    CHECK -->|No| LOGIN
    CHECK -->|Yes| ACTION

    ACTION -->|Add| ADD
    ACTION -->|Edit or delete| EDIT
    ACTION -->|Manage users| ROLE

    ADD --> DATA
    EDIT --> DATA

    ROLE -->|No| DENIED
    ROLE -->|Yes| ADMIN
    ADMIN --> USERS

    classDef action fill:#DCEBFF,stroke:#174F84,color:#111111,stroke-width:2px,font-size:26px;
    classDef decision fill:#FFF2B2,stroke:#6B5200,color:#111111,stroke-width:2px,font-size:26px;
    classDef database fill:#DDF3E2,stroke:#276738,color:#111111,stroke-width:2px,font-size:26px;
    classDef denied fill:#FFDADA,stroke:#991B1B,color:#111111,stroke-width:2px,font-size:26px;

    class USER,ACCOUNT,VIEW,LOGIN,ADD,EDIT,ADMIN action;
    class CHECK,ACTION,ROLE decision;
    class DATA,USERS database;
    class DENIED denied;
```
### Application Navigation and Data Management
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 40, "rankSpacing": 45, "curve": "linear"}}}%%

flowchart TB
    USER["Washtenaw 2030<br/>Team Member"]
    HOME["Home"]

    CONG["Browse and search<br/>congregations"]
    CONTACTS["Browse and search<br/>contacts"]
    CASES["View case studies"]
    ADD["Add information"]

    PROFILE["View congregation profile<br/>Contacts, facilities, additions,<br/>solar potential, and climate work"]

    EDIT["Edit congregation information"]
    FORM["Complete data form"]
    SAVE["Save changes"]
    UPDATED["View updated<br/>congregation profile"]

    USER --> HOME

    HOME --> CONG
    HOME --> CONTACTS
    HOME --> CASES
    HOME --> ADD

    CONG -->|Select congregation| PROFILE
    PROFILE -->|Choose Edit| EDIT

    ADD --> FORM
    EDIT --> FORM
    FORM --> SAVE
    SAVE --> UPDATED

    classDef person fill:#FFF2B2,stroke:#6B5200,color:#111111,stroke-width:2px,font-size:26px;
    classDef page fill:#DCEBFF,stroke:#174F84,color:#111111,stroke-width:2px,font-size:26px;
    classDef action fill:#FFE1A8,stroke:#8A4500,color:#111111,stroke-width:2px,font-size:26px;

    class USER person;
    class HOME,CONG,CONTACTS,CASES,PROFILE,UPDATED page;
    class ADD,EDIT,FORM,SAVE action;

```

## Installation

### 1. Clone the Repository

```bash
git clone git@github.com:remecca4/Washtenaw2030_HOW_DB.git
cd Washtenaw2030_HOW_DB
```


### 2. Create a Virtual Environment
Use **Python 3.12**
```bash
python -m venv .venv
```

Activate the virtual environment.

#### macOS or Linux

```bash
source .venv/bin/activate
```

#### Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Environment Variables

For local development, create a `.env` file and ensure the application loads it. For Azure deployment, configure these values under **App Service → Environment variables → App settings**:

```dotenv
SECRET_KEY=your_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
DATABASE_URL=your_postgresql_connection_string
```

## Azure Deployment

The application is deployed to **Azure App Service**, with data stored in **Azure Database for PostgreSQL flexible server**. Case-study images are hosted by Cloudinary.

### Deployment Workflow

The GitHub Actions workflow in `.github/workflows/`:

1. Runs when changes are pushed to `main`, or when manually triggered.
2. Sets up Python 3.12.
3. Creates a temporary virtual environment and installs `requirements.txt` to check dependency installation.
4. Uploads the application source as a deployment artifact, excluding the temporary virtual environment.
5. Deploys the artifact to Azure App Service using `azure/webapps-deploy@v3`.

Azure's Oryx build installs the production dependencies during deployment.


### App Service Configuration

Configure the App Service runtime to use **Python 3.12**.

Set the startup command to:

```bash
gunicorn --bind 0.0.0.0:8000 --access-logfile - --error-logfile - app:app
```

## Running the Application Locally

Start the Flask server:

```bash
python app.py
```

Then open the application in your browser:

```text
http://localhost:5000
```

## Creating the First Admin

If no administrator exists in the database, manually insert an approved user with the role `admin` into the `users` table.

Administrators can:

- Approve new users
- Reject signup requests
- Create new users
- Remove users
- Manage database records

> [!IMPORTANT]
> Store only a properly hashed password. Do not insert a plain-text password into the database. Use a unique, strong password.

### 1. Connect to PostgreSQL

Connect to PostgreSQL in your terminal using `psql`.

### 2. Generate the password hash

Open a second terminal with the project's virtual environment activated. Run this script to generate a Flask-Bcrypt password hash:

```bash
python - <<'PY'
from flask_bcrypt import Bcrypt
from getpass import getpass

password = getpass("New admin password: ")
confirmation = getpass("Confirm password: ")

if password != confirmation:
    raise SystemExit("Passwords do not match.")

bcrypt = Bcrypt()
print(bcrypt.generate_password_hash(password).decode("utf-8"))
PY
```

The password will not display while typing. Copy the generated hash.


### 3. Insert the administrator

In your `psql` terminal, replace the email and hash placeholders and run:

```sql
INSERT INTO users (
    email,
    password_hash,
    role,
    congregation_id,
    approved
)
VALUES (
    'your-admin-email@example.com',
    'PASTE_GENERATED_HASH_HERE',
    'admin',
    NULL,
    TRUE
)
RETURNING id, email, role, approved;
```


Exit `psql` with `\q`, then log in to the website using the email and original password—not the hash.

> [!WARNING]
> Do not commit passwords or generated password hashes to the repository, or print them in application logs.

## Example Usage

### Viewing Congregation Data

<p align="center">
  <img
    src="docs/view_cong.gif"
    alt="Demonstration of viewing congregation data"
    width="850"
  />
</p>

### Editing Congregation Data

<p align="center">
  <img
    src="docs/edit_cong.gif"
    alt="Demonstration of editing congregation data"
    width="850"
  />
</p>

### Adding a New Congregation


<p align="center">
  <img
    src="docs/add_datap1.gif"
    alt="Demonstration of adding a new congregation"
    width="850"
  />
</p>

### Adding a New Contact

<p align="center">
  <img
    src="docs/add_datap2.gif"
    alt="Demonstration of adding a new contact"
    width="850"
  />
</p>

## Customizing for Your Own HOW Database

To adapt this system for another organization:

1. Update the database schema to match your data requirements.
2. Modify the CSV parsing logic in `parse_csv.py`.
3. Adjust form fields in `templates/forms.html`.
4. Adjust the congregation view in `templates/congregations.html`.
5. Update the branding and user interface.
6. Deploy your instance using Azure or another hosting platform.

Because the database logic is centralized in `db_manager.py`, most customization can be completed without modifying the main application logic.

## Frequently Asked Questions

### Can I add multiple administrators to the website?

Yes. You can add as many administrators as needed.

### Do I have to use Azure to deploy the application?

No. The current deployment uses Azure App Service and Azure Database for PostgreSQL flexible server, but the application can run on other platforms that support Python, Flask, Gunicorn, and PostgreSQL.

Update the deployment workflow, startup command, environment variables, and database networking for your chosen platform.

### Can I change data after entering it through the website?

Yes. Authorized users can edit or delete data entered through the website.

## Author

**Rachel Mecca**

Computer Science  
University of Michigan