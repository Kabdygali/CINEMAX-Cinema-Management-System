# CINEMAX – Cinema Management System

## 1. Project Overview

CINEMAX is a Cinema Management System developed using Python, Flask, and PostgreSQL. The system allows customers to explore movies, view showtimes, make bookings, and manage their reservations. Administrators can manage cinema operations and monitor booking information through an administrative dashboard.

## 2. Technologies Used

- Python
- Flask
- PostgreSQL
- SQL
- HTML and CSS

## 3. Project Structure

```text
CINEMAX/
│
├── app/
├── Cinema_Management_System_FULL_CORRECTED.sql
├── README.md
├── README_KZ.md
├── config.py
├── requirements.txt
└── run.py
```

## 4. Installation and Setup

### 4.1. Clone the Repository

```bash
git clone https://github.com/Kabdygali/CINEMAX-Cinema-Management-System.git
cd CINEMAX-Cinema-Management-System
```

### 4.2. Create a PostgreSQL Database

1. Open pgAdmin.
2. Create a database named `cinema_management_system`.
3. Open Query Tool.
4. Execute the `Cinema_Management_System_FULL_CORRECTED.sql` file.

### 4.3. Set Up Python Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 4.4. Configure Database Connection

Configure the PostgreSQL connection settings in accordance with the project's `config.py` file.

Do not publish database passwords or other secret credentials on GitHub.

## 5. Run the Application

Start the application:

```bash
python run.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

## 6. Main System Features

- Customer registration and login
- Movie catalogue
- Cinema and hall information
- Showtime management
- Booking and ticket management
- Administrative dashboard
- Booking and revenue analytics

## 7. Database

The project uses PostgreSQL as its database management system. The database structure and initial data are provided in:

`Cinema_Management_System_FULL_CORRECTED.sql`

## 8. Project Documentation

For the Kazakh version of the installation guide, see `README_KZ.md`.
