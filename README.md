# Task Manager API

A Task Management REST API built with Django REST Framework that allows users to create, update, delete, search, filter, and manage tasks securely.

## Features

- JWT Authentication
- Task CRUD Operations
- Owner-Based Access Control
- Custom Permissions
- Filtering by Status
- Search Functionality
- Ordering
- Pagination
- Swagger/OpenAPI Documentation
- RESTful API Design

## Tech Stack

- Python
- Django
- Django REST Framework
- Simple JWT
- Django Filter
- drf-spectacular (Swagger/OpenAPI)
- SQLite

## Project Structure

```text
tasks/
├── models.py
├── serializers.py
├── views.py
├── permissions.py
├── urls.py
```

## API Endpoints

### Authentication

```http
POST /api/token/
POST /api/token/refresh/
```

### Tasks

```http
GET     /tasks/
POST    /tasks/

GET     /tasks/<id>/
PATCH   /tasks/<id>/
DELETE  /tasks/<id>/
```

## Filtering

Filter tasks by status:

```http
GET /tasks/?status=todo
GET /tasks/?status=in_progress
GET /tasks/?status=done
```

## Search

Search by title or description:

```http
GET /tasks/?search=django
```

## Ordering

Order results by:

```http
GET /tasks/?ordering=created_at
GET /tasks/?ordering=-created_at

GET /tasks/?ordering=deadline
GET /tasks/?ordering=-deadline
```

## Pagination

```http
GET /tasks/?page=1
GET /tasks/?page=2
```

## Installation

Clone the repository:

```bash
git clone git@github.com:elya3243/drf-task-manager-api.git
cd drf-task-manager-api
```

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

## API Documentation

Swagger UI:

```text
/api/docs/
```

OpenAPI Schema:

```text
/api/schema/
```

## Future Improvements

- PostgreSQL Support
- Docker Integration
- Automated Testing
- User Registration Endpoint
- Task Categories
- Task Priority Levels

## Author

**Elyas Derakhshanfar**

GitHub: https://github.com/elya3243

LinkedIn: https://www.linkedin.com/in/elyas-derakhshanfar/