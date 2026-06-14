# CodeCraftHub – Personalized Learning Platform

A beginner-friendly **REST API** for tracking learning courses, built with **Python** and **Flask**. CodeCraftHub lets developers create, read, update, and delete courses without using a database — all data is stored in a simple JSON file.

---

## Table of Contents

1. [Project Description](#project-description)
2. [Features](#features)
3. [Technologies Used](#technologies-used)
4. [Project Structure](#project-structure)
5. [Prerequisites](#prerequisites)
6. [Installation Guide](#installation-guide)
7. [Running the Application](#running-the-application)
8. [API Documentation](#api-documentation)
9. [Data Model](#data-model)
10. [Validation Rules](#validation-rules)
11. [Testing the API](#testing-the-api)
12. [Example Workflow](#example-workflow)
13. [Error Handling](#error-handling)
14. [Troubleshooting Guide](#troubleshooting-guide)
15. [Future Enhancements](#future-enhancements)
16. [Learning Outcomes](#learning-outcomes)
17. [Conclusion](#conclusion)

---

## Project Description

### What does this project do?

**CodeCraftHub** is a lightweight learning management platform that helps developers organize courses they want to learn. Through a REST API, you can:

- Add new courses with a name, description, target date, and status
- View all courses or a single course by ID
- Update course details as you make progress
- Delete courses you no longer need

All course data is saved to `courses.json`, so your data persists even after restarting the server.

### Why was it created?

This project was designed as a hands-on learning tool for students and beginner developers who want to understand:

- How REST APIs work
- How Flask handles HTTP requests
- How CRUD operations are implemented
- How to validate input and return meaningful errors
- How to store data without a traditional database

### Technologies used

| Technology | Role |
| ---------- | ---- |
| Python 3 | Core programming language |
| Flask | Web framework for building the REST API |
| JSON | Data storage format (`courses.json`) |
| REST | API architecture (HTTP methods + endpoints) |
| curl | Command-line tool for testing endpoints |

### Learning objectives

By working with CodeCraftHub, you will learn to:

- Build a production-style REST API with Flask
- Implement Create, Read, Update, and Delete (CRUD) operations
- Validate user input and handle errors gracefully
- Persist data using Python's built-in `json` module
- Test APIs using `curl` from the terminal

---

## Features

- **Full CRUD API** — Create, read, update, and delete courses
- **JSON file persistence** — No database setup required; data stored in `courses.json`
- **Auto-generated IDs** — Course IDs start at `1` and increment automatically
- **Auto-generated timestamps** — `created_at` is set when a course is created
- **Input validation** — Required fields, date format, and status values are validated
- **Consistent JSON responses** — Every endpoint returns a predictable structure
- **Clear error messages** — Beginner-friendly messages for invalid requests
- **Partial updates** — Update one or more fields with a single PUT request
- **Course statistics** — `GET /api/courses/stats` returns status counts and percentages
- **File auto-creation** — `courses.json` is created automatically if missing
- **Detailed code comments** — `app.py` is heavily commented for learning purposes

---

## Technologies Used

- **Python** — Backend logic and file handling
- **Flask** — HTTP routing and JSON responses
- **JSON** — Lightweight data storage
- **REST API** — Standard HTTP methods (`GET`, `POST`, `PUT`, `DELETE`)
- **curl** — API testing from the command line

---

## Project Structure

```text
codecrafthub/
├── app.py                 # Main Flask application (all API logic)
├── courses.json           # Course data storage (auto-created)
├── requirements.txt       # Python dependencies
├── API_TESTING_GUIDE.md   # Detailed API testing guide (optional)
└── README.md              # Project documentation (this file)
```

| File | Purpose |
| ---- | ------- |
| `app.py` | Contains the Flask app, helper functions, validation, CRUD endpoints, and server startup |
| `courses.json` | Stores all course records as a JSON array; created automatically on first run |
| `requirements.txt` | Lists required packages (`Flask`, `Werkzeug`) for `pip install` |
| `API_TESTING_GUIDE.md` | Extended testing guide with happy-path and error test cases |
| `README.md` | Project overview, setup instructions, and API reference |

---

## Prerequisites

Before running CodeCraftHub, ensure **Python 3** and **pip** are installed.

### Check Python version

**Windows / macOS / Linux:**

```bash
python --version
```

or

```bash
python3 --version
```

Expected output example: `Python 3.10.0` or higher.

### Check pip version

```bash
pip --version
```

or

```bash
pip3 --version
```

> **Note:** On some systems, use `python3` and `pip3` instead of `python` and `pip`.

---

## Installation Guide

### Step 1: Get the project

**Option A — Clone from GitHub:**

```bash
git clone <your-repository-url>
cd codecrafthub
```

**Option B — Download and extract:**

1. Download the project ZIP file
2. Extract it
3. Open a terminal in the `codecrafthub` folder

### Step 2: Create a virtual environment (recommended)

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` at the start of your terminal prompt.

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt` contents:**

```text
Flask==3.0.0
Werkzeug==3.0.1
```

### Step 4: Verify installation

```bash
pip show Flask
```

You should see Flask version details without errors.

---

## Running the Application

### Start the server

From the `codecrafthub` folder:

```bash
python app.py
```

### Expected startup output

```text
============================================================
CodeCraftHub - Learning Management REST API
============================================================
Server URL     : http://0.0.0.0:5000
Data file path : ...\codecrafthub\courses.json
Debug mode     : Enabled
============================================================
 * Running on http://0.0.0.0:5000
```

### Default application URL

```text
http://localhost:5000
```

Keep the terminal running while using the API. Open a **second terminal** for `curl` commands.

### Quick health check

```bash
curl http://localhost:5000/api/courses
```

Expected response when no courses exist:

```json
{
  "success": true,
  "message": "Courses retrieved successfully",
  "data": []
}
```

---

## API Documentation

**Base URL:** `http://localhost:5000`

All responses follow this structure:

**Success:**

```json
{
  "success": true,
  "message": "Description of what happened",
  "data": {}
}
```

**Error:**

```json
{
  "success": false,
  "message": "Description of the error"
}
```

---

### Create Course

| | |
| --- | --- |
| **Method** | `POST` |
| **Endpoint** | `/api/courses` |
| **Purpose** | Add a new course to the platform |

**Request headers:**

```text
Content-Type: application/json
```

**Request body:**

```json
{
  "name": "Python Fundamentals",
  "description": "Learn Python programming from scratch",
  "target_date": "2026-12-31",
  "status": "Not Started"
}
```

**Success response (201 Created):**

```json
{
  "success": true,
  "message": "Course created successfully",
  "data": {
    "id": 1,
    "name": "Python Fundamentals",
    "description": "Learn Python programming from scratch",
    "target_date": "2026-12-31",
    "status": "Not Started",
    "created_at": "2026-06-14 10:30:00"
  }
}
```

**HTTP status codes:**

| Code | Meaning |
| ---- | ------- |
| 201 | Course created successfully |
| 400 | Validation error or invalid JSON |
| 500 | Server or file error |

---

### Get All Courses

| | |
| --- | --- |
| **Method** | `GET` |
| **Endpoint** | `/api/courses` |
| **Purpose** | Retrieve every course in the system |

**Success response (200 OK):**

```json
{
  "success": true,
  "message": "Courses retrieved successfully",
  "data": [
    {
      "id": 1,
      "name": "Python Fundamentals",
      "description": "Learn Python programming from scratch",
      "target_date": "2026-12-31",
      "status": "Not Started",
      "created_at": "2026-06-14 10:30:00"
    }
  ]
}
```

---

### Get Course By ID

| | |
| --- | --- |
| **Method** | `GET` |
| **Endpoint** | `/api/courses/{id}` |
| **Purpose** | Retrieve a single course by its ID |

**Example:** `GET /api/courses/1`

**Success response (200 OK):**

```json
{
  "success": true,
  "message": "Course retrieved successfully",
  "data": {
    "id": 1,
    "name": "Python Fundamentals",
    "description": "Learn Python programming from scratch",
    "target_date": "2026-12-31",
    "status": "Not Started",
    "created_at": "2026-06-14 10:30:00"
  }
}
```

**Error response (404 Not Found):**

```json
{
  "success": false,
  "message": "Course not found"
}
```

---

### Update Course

| | |
| --- | --- |
| **Method** | `PUT` |
| **Endpoint** | `/api/courses/{id}` |
| **Purpose** | Update one or more fields of an existing course |

**Request body (partial update supported):**

```json
{
  "status": "In Progress"
}
```

**Success response (200 OK):**

```json
{
  "success": true,
  "message": "Course updated successfully",
  "data": {
    "id": 1,
    "name": "Python Fundamentals",
    "description": "Learn Python programming from scratch",
    "target_date": "2026-12-31",
    "status": "In Progress",
    "created_at": "2026-06-14 10:30:00"
  }
}
```

**HTTP status codes:**

| Code | Meaning |
| ---- | ------- |
| 200 | Course updated successfully |
| 400 | Validation error |
| 404 | Course not found |
| 500 | Server or file error |

---

### Delete Course

| | |
| --- | --- |
| **Method** | `DELETE` |
| **Endpoint** | `/api/courses/{id}` |
| **Purpose** | Permanently remove a course |

**Success response (200 OK):**

```json
{
  "success": true,
  "message": "Course deleted successfully",
  "data": {
    "id": 1,
    "name": "Python Fundamentals",
    "description": "Learn Python programming from scratch",
    "target_date": "2026-12-31",
    "status": "In Progress",
    "created_at": "2026-06-14 10:30:00"
  }
}
```

**Error response (404 Not Found):**

```json
{
  "success": false,
  "message": "Course not found"
}
```

---

### Get Course Statistics

| | |
| --- | --- |
| **Method** | `GET` |
| **Endpoint** | `/api/courses/stats` |
| **Purpose** | Return counts and percentages of courses grouped by status |

**Success response (200 OK) — mixed statuses:**

```json
{
  "success": true,
  "message": "Course statistics retrieved successfully",
  "data": {
    "total_courses": 10,
    "not_started": 4,
    "in_progress": 3,
    "completed": 3,
    "completion_percentage": 30.0,
    "in_progress_percentage": 30.0,
    "not_started_percentage": 40.0
  }
}
```

**Success response (200 OK) — no courses:**

```json
{
  "success": true,
  "message": "Course statistics retrieved successfully",
  "data": {
    "total_courses": 0,
    "not_started": 0,
    "in_progress": 0,
    "completed": 0,
    "completion_percentage": 0.0,
    "in_progress_percentage": 0.0,
    "not_started_percentage": 0.0
  }
}
```

**Usage notes:**

- Read-only endpoint — no request body required
- Percentages are rounded to one decimal place
- When `total_courses` is `0`, all percentages return `0.0`
- Courses with unexpected status values are counted in totals but not in status buckets

**HTTP status codes:**

| Code | Meaning |
| ---- | ------- |
| 200 | Statistics retrieved successfully |
| 500 | File read error or server error |

---

## Data Model

Each course is stored as a JSON object with the following structure:

```json
{
  "id": 1,
  "name": "Python Fundamentals",
  "description": "Learn Python programming from scratch",
  "target_date": "2026-12-31",
  "status": "Not Started",
  "created_at": "2026-06-14 10:30:00"
}
```

### Field reference

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `id` | Integer | Auto-generated | Unique course identifier; starts at `1` |
| `name` | String | Yes | Name of the course |
| `description` | String | Yes | Short description of what the course covers |
| `target_date` | String | Yes | Target completion date in `YYYY-MM-DD` format |
| `status` | String | Yes | Current progress: `Not Started`, `In Progress`, or `Completed` |
| `created_at` | String | Auto-generated | Timestamp when the course was created (`YYYY-MM-DD HH:MM:SS`) |

### Storage format

All courses are stored in `courses.json` as a JSON array:

```json
[
  {
    "id": 1,
    "name": "Python Fundamentals",
    "description": "Learn Python programming from scratch",
    "target_date": "2026-12-31",
    "status": "Not Started",
    "created_at": "2026-06-14 10:30:00"
  }
]
```

---

## Validation Rules

### Required fields (POST)

When creating a course, all of the following are required:

- `name`
- `description`
- `target_date`
- `status`

### Allowed status values

Only these exact values are accepted:

| Status | Meaning |
| ------ | ------- |
| `Not Started` | Course has not been started yet |
| `In Progress` | Course is currently being studied |
| `Completed` | Course has been finished |

### Date format

- `target_date` must be a string in **`YYYY-MM-DD`** format
- Valid example: `"2026-12-31"`
- Invalid examples: `"31-12-2026"`, `"2026/12/31"`, `"Dec 31, 2026"`

### ID generation

- IDs are **auto-generated** — do not send `id` in POST requests
- First course receives `id: 1`
- Each new course receives `max(existing_id) + 1`

### Timestamp generation

- `created_at` is set automatically when a course is created
- Format: `YYYY-MM-DD HH:MM:SS` (example: `"2026-06-14 10:30:00"`)
- `created_at` is **not** updated when a course is modified

### Update rules (PUT)

- At least one of `name`, `description`, `target_date`, or `status` must be provided
- Only fields included in the request body are updated
- All provided fields must pass the same validation rules as create

---

## Testing the API

Use `curl` in a terminal while the Flask server is running.

> **Windows tip:** Use `curl.exe` if `curl` is aliased to PowerShell.

### Create a course

```bash
curl -X POST http://localhost:5000/api/courses \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Python Fundamentals\",\"description\":\"Learn Python from scratch\",\"target_date\":\"2026-12-31\",\"status\":\"Not Started\"}"
```

**Expected:** `201 Created` with course data including `id` and `created_at`.

### Get all courses

```bash
curl http://localhost:5000/api/courses
```

**Expected:** `200 OK` with a `data` array of all courses.

### Get course by ID

```bash
curl http://localhost:5000/api/courses/1
```

**Expected:** `200 OK` with the course object in `data`.

### Update a course

```bash
curl -X PUT http://localhost:5000/api/courses/1 \
  -H "Content-Type: application/json" \
  -d "{\"status\":\"In Progress\"}"
```

**Expected:** `200 OK` with updated course showing `"status": "In Progress"`.

### Delete a course

```bash
curl -X DELETE http://localhost:5000/api/courses/1
```

**Expected:** `200 OK` with the deleted course in `data`.

### Get course statistics

```bash
curl http://localhost:5000/api/courses/stats
```

**Expected:** `200 OK` with status counts and percentages in `data`.

For a complete testing guide with error cases, see **[API_TESTING_GUIDE.md](./API_TESTING_GUIDE.md)**.

---

## Example Workflow

Follow this sequence to test the full lifecycle of a course:

### Step 1 — Create a course

```bash
curl -X POST http://localhost:5000/api/courses \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Flask REST APIs\",\"description\":\"Learn to build REST APIs\",\"target_date\":\"2026-09-30\",\"status\":\"Not Started\"}"
```

Course is created with `id: 1` and saved to `courses.json`.

### Step 2 — Retrieve all courses

```bash
curl http://localhost:5000/api/courses
```

Confirms the new course appears in the list.

### Step 3 — Retrieve a specific course

```bash
curl http://localhost:5000/api/courses/1
```

Returns the full details for course `id: 1`.

### Step 4 — Update the course

```bash
curl -X PUT http://localhost:5000/api/courses/1 \
  -H "Content-Type: application/json" \
  -d "{\"status\":\"In Progress\",\"description\":\"Building REST APIs with Flask and JSON\"}"
```

Status and description are updated; `created_at` stays the same.

### Step 5 — Delete the course

```bash
curl -X DELETE http://localhost:5000/api/courses/1
```

Course is removed from `courses.json`.

### Step 6 — Verify deletion

```bash
curl http://localhost:5000/api/courses/1
```

**Expected:**

```json
{
  "success": false,
  "message": "Course not found"
}
```

---

## Error Handling

The API returns clear JSON error messages for common problems.

### Missing required fields

**Request:** POST without `status`

```json
{
  "success": false,
  "message": "Missing required fields: status"
}
```

**HTTP status:** `400 Bad Request`

### Invalid status value

**Request:** POST with `"status": "Pending"`

```json
{
  "success": false,
  "message": "Invalid status value. Allowed values: \"Completed\", \"In Progress\", \"Not Started\""
}
```

**HTTP status:** `400 Bad Request`

### Invalid date format

**Request:** POST with `"target_date": "31-12-2026"`

```json
{
  "success": false,
  "message": "Invalid target_date format. Use YYYY-MM-DD"
}
```

**HTTP status:** `400 Bad Request`

### Course not found

**Request:** GET `/api/courses/999`

```json
{
  "success": false,
  "message": "Course not found"
}
```

**HTTP status:** `404 Not Found`

### Invalid JSON payload

**Request:** POST with malformed JSON

```json
{
  "success": false,
  "message": "Invalid JSON payload"
}
```

**HTTP status:** `400 Bad Request`

### Empty request body

```json
{
  "success": false,
  "message": "Request body cannot be empty"
}
```

**HTTP status:** `400 Bad Request`

### File access issues

If `courses.json` is corrupted or unreadable:

```json
{
  "success": false,
  "message": "Invalid JSON in courses file: ..."
}
```

**HTTP status:** `500 Internal Server Error`

---

## Troubleshooting Guide

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| **Flask not installed** | Dependencies not installed | Run `pip install -r requirements.txt` |
| **ModuleNotFoundError: No module named 'flask'** | Flask missing from environment | Activate virtual environment, then `pip install Flask` |
| **Port 5000 already in use** | Another process uses port 5000 | Stop the other process or change port in `app.py` |
| **Permission denied** | Cannot read/write `courses.json` | Check file/folder permissions |
| **courses.json not created** | Server not started yet | Run `python app.py` — file is auto-created |
| **Invalid JSON in courses.json** | File manually corrupted | Reset file contents to `[]` |
| **Endpoint returns 404** | Wrong URL | Use `/api/courses`, not `/courses` |
| **curl: command not found** | curl not installed | Install curl or use Postman |
| **Connection refused** | Server not running | Start server with `python app.py` |

### Windows: Port 5000 in use

```bash
netstat -ano | findstr :5000
taskkill /PID <process_id> /F
```

### Reset test data

Set `courses.json` to:

```json
[]
```

Then restart the server.

---

## Future Enhancements

Possible improvements for future versions:

- **Search** — Filter courses by name, status, or date range
- **User authentication** — Login and per-user course lists
- **Database integration** — SQLite or PostgreSQL instead of JSON file
- **Frontend dashboard** — Web UI for managing courses visually
- **Pagination** — Return courses in pages for large datasets
- **Docker support** — Containerized deployment
- **Unit tests** — Automated test suite with `pytest`
- **API versioning** — `/api/v1/courses` for backward compatibility
- **Export/import** — Backup and restore course data

---

## Learning Outcomes

By building and using CodeCraftHub, you will gain practical experience in:

| Topic | What you learn |
| ----- | -------------- |
| **Flask fundamentals** | Routes, request handling, JSON responses |
| **REST API development** | Designing endpoints with proper HTTP methods |
| **CRUD operations** | Create, Read, Update, Delete data through an API |
| **JSON file handling** | Read/write persistent data with Python's `json` module |
| **Input validation** | Reject bad data before it reaches storage |
| **Error handling** | Return helpful messages and correct status codes |
| **API testing with curl** | Send requests and inspect responses from the terminal |
| **Project structure** | Organize a small but complete backend application |

---

## Conclusion

**CodeCraftHub** is a practical introduction to backend development with Python and Flask. It demonstrates how to build a fully functional REST API with validation, error handling, and file-based persistence — all without the complexity of a database.

Whether you are a student, a self-taught developer, or exploring REST APIs for the first time, this project provides a solid foundation for building more advanced applications in the future.

---

**Happy learning!**
