# FastAPI Practice

A collection of notes and examples written while learning Python API development with FastAPI.

## Contents

- [Learning notes](learning.txt): HTTP methods, path and query parameters, request handling and related API basics.
- `mockdata.py`: sample data for learning API responses.
- [Task manager](Task%20manager/): a small REST API for creating, retrieving, updating and deleting tasks using FastAPI, SQLAlchemy and Pydantic.

## Try the task manager

Install FastAPI, Uvicorn, SQLAlchemy and pydantic-settings, plus the database driver appropriate for your own connection string. Set `DB_CONNECTION` in a local environment file.

```bash
cd "Task manager"
uvicorn app:app --reload
```

Open `http://127.0.0.1:8000/docs` to explore the API.
