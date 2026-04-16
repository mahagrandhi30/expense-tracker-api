# Expense Tracker API

A backend REST API built using Django and Django REST Framework to manage daily expenses, categorize spending, and generate summary reports.

This project reflects real-world backend patterns such as user-based data isolation, authentication, and reporting — similar to systems used in client data workflows.

---

## Features

* User registration and authentication (JWT)
* Role-based access control (Admin, User)
* Create, update, delete expenses
* Category-based expense tracking
* Filter expenses by date range
* Monthly expense summary reports
* User-specific data isolation (no cross-access)

---

## Tech Stack

* Python
* Django
* Django REST Framework
* MySQL
* JWT Authentication

---

## Project Structure

```
expense-tracker-api/
│── config/
│── expenses/
│── manage.py
│── requirements.txt
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/mahagrandhi30/expense-tracker-api.git
cd expense-tracker-api
```

### 2. Create virtual environment

```
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

### 4. Configure database

Update `settings.py` with your MySQL credentials.

### 5. Run migrations

```
python manage.py migrate
```

### 6. Start server

```
python manage.py runserver
```

---

## Authentication

This project uses JWT authentication.

After login, include token in headers:

```
Authorization: Bearer <your_token>
```

---

## API Endpoints

### Auth

* POST `/api/register/`
* POST `/api/token/`

### Expenses

* GET `/api/expenses/`
* POST `/api/expenses/`
* GET `/api/expenses/<id>/`
* PUT `/api/expenses/<id>/`
* DELETE `/api/expenses/<id>/`

### Reports

* GET `/api/reports/monthly/`
* GET `/api/reports/category/`

---

## Why this project?

This project was built to simulate backend systems used in real-world applications involving:

* Structured data handling
* Reporting and aggregation
* Access control
* API performance optimization

It closely reflects the kind of work done in client data projects like dashboard reporting and pipeline-based processing.

---

## Future Improvements

* Pagination and filtering improvements
* Swagger API documentation
* Docker setup
* Unit and integration tests

