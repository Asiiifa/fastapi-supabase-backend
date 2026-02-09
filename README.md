# FastAPI + Supabase Backend API

## Project Overview

This project is a simple backend API built using **FastAPI** and **Supabase** database.
It allows users to fetch learning resources and add new resources through REST APIs.

---

## Tech Stack

* Python
* FastAPI
* Supabase (PostgreSQL cloud database)
* Uvicorn (ASGI server)

---

## Features

* Fetch all resources from database
* Add new resources via API
* JSON structured responses
* Environment variables used for security
* Swagger documentation for testing APIs

---

## API Endpoints

### 1. Get Resources

**GET /resources**

Returns all stored learning resources.

---

### 2. Add Resource

**POST /add-resource**

Example request body:

```
{
  "title": "AI Course",
  "type": "video",
  "link": "https://example.com"
}
```

Adds a new resource to the database.

---

## Setup Instructions

1. Clone repository or download project files
2. Install dependencies:

```
pip install -r requirements.txt
```

3. Create `.env` file:

```
SUPABASE_URL=your_url
SUPABASE_KEY=your_key
```

4. Run backend server:

```
uvicorn main:app --reload
```

5. Open API docs:

```
http://127.0.0.1:8000/docs
```
<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/6a004186-e597-4eb5-8bc3-a7a1496eeffa" />

---

## Notes

* `.env` file should not be shared publicly.
* Supabase database is used for storing resources.
* Swagger UI helps in testing APIs without frontend.

---

## Author

Backend assignment project for API development practice.
