# FastAPI Product Inventory

## Description

This is a simple product inventory system built using FastAPI and PostgreSQL.
It provides basic CRUD operations to manage products such as adding, updating, deleting, and viewing items.

This project was mainly created to practice backend development and understand how FastAPI works with databases.

---

## Learning Focus

* Building REST APIs using FastAPI
* Using Pydantic for data validation
* Connecting FastAPI with PostgreSQL
* Working with SQLAlchemy ORM
* Managing database sessions
* Handling CORS for frontend integration

> Note: The frontend (React) part is not built from scratch and was used only for testing API integration.

---

## Features

* Add new products
* Get all products
* Get product by ID
* Update product
* Delete product
* Database integration with PostgreSQL

---

## Tech Stack

* FastAPI
* SQLAlchemy
* PostgreSQL
* Pydantic
* Uvicorn
* React (for testing frontend)

---

## Project Structure

```
FASTAPI/
│
├── main.py                 # FastAPI app with all API endpoints
├── models.py               # Pydantic models (request/response)
├── database.py             # Database connection setup
├── database_models.py      # SQLAlchemy models (tables)
├── test_app.py             # Test file for FastAPI setup
│
├── frontend/               # React frontend (reference)
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── myenv/                  # Virtual environment (not pushed to GitHub)
└── README.md
```

---

## How to Run

### Backend

```bash
python -m venv myenv
myenv\Scripts\activate
pip install fastapi uvicorn sqlalchemy psycopg2-binary
uvicorn main:app --reload
```

API will run on: http://127.0.0.1:8000
Swagger docs: http://127.0.0.1:8000/docs

---

### Frontend

```bash
cd frontend
npm install
npm start
```

Frontend will run on: http://localhost:3000

---
