# University Attendance API

A small Flask REST API for tracking student attendance. Students clock in and out of class, and the request is checked against a Bluetooth ID. A stay of 30 minutes or more counts as **Present**.

This was my first Python app.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The server starts at `http://127.0.0.1:5000`. On first run it creates a SQLite database with sample data.

## Endpoints

| Method | Path | What it does |
|--------|------|--------------|
| GET | `/student` | List students |
| GET | `/student/<id>` | One student with lectures and attendance |
| POST | `/student/create` | Add a student (`name`, `student_code`, `lecture_id`, optional `year`) |
| GET | `/teacher` | List teachers |
| GET | `/lecture` | List lectures |
| GET | `/classes` | List classes |
| GET | `/attendance` | List attendance records |
| POST | `/attendance` | Clock in or out (`student_code`, `type`: `in` / `out`, `bluetooth`) |
| DELETE | `/attendance/<id>` | Delete a record |

## Limitations

This is a learning project, not ready for real use:

- No login: anyone who can reach the server can read, add or delete data
- The Bluetooth check compares against one hardcoded test value
- Clock-in picks the first class for the student's lectures, ignoring class times
- The secret key is a placeholder and debug mode is on
