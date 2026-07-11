# Task Manager API

A RESTful Task Management API built with Django REST Framework. This project allows authenticated users to manage their personal tasks securely with JWT authentication, custom permissions, filtering, searching, ordering, pagination, and PostgreSQL.

---

## Features

* JWT Authentication
* Task CRUD Operations
* Owner-Based Access Control
* Custom Permissions
* Filtering by Status
* Search Functionality
* Ordering
* Pagination
* PostgreSQL Database Integration
* RESTful API Design

---

## Tech Stack

* Python
* Django
* Django REST Framework
* PostgreSQL
* Simple JWT
* Django Filter

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/elya3243/task_manager.git
cd task_manager
```

### 2. Create and activate a virtual environment

Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the database

Create a PostgreSQL database and update the `DATABASES` configuration in `settings.py`.

Example:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "taskmanagerdb",
        "USER": "your_username",
        "PASSWORD": "your_password",
        "HOST": "127.0.0.1",
        "PORT": "5432"
    }
}
```

> Replace the database credentials with your own PostgreSQL configuration.

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Create a superuser (Optional)

```bash
python manage.py createsuperuser
```

### 7. Run the development server

```bash
python manage.py runserver
```

---

## API Endpoints

| Method | Endpoint              | Description                          |
| ------ | --------------------- | ------------------------------------ |
| POST   | `/api/token/`         | Obtain JWT access and refresh tokens |
| POST   | `/api/token/refresh/` | Refresh access token                 |
| GET    | `/api/tasks/`         | List authenticated user's tasks      |
| POST   | `/api/tasks/`         | Create a new task                    |
| GET    | `/api/tasks/<id>/`    | Retrieve a task                      |
| PUT    | `/api/tasks/<id>/`    | Update a task                        |
| PATCH  | `/api/tasks/<id>/`    | Partially update a task              |
| DELETE | `/api/tasks/<id>/`    | Delete a task                        |

---

## Query Parameters

### Filter by status

```
/api/tasks/?status=todo
```

### Search

```
/api/tasks/?search=meeting
```

### Ordering

```
/api/tasks/?ordering=deadline
```

or

```
/api/tasks/?ordering=-created_at
```

---

## Authentication

All task endpoints require JWT authentication.

Example:

```
Authorization: Bearer <your_access_token>
```

---

## Future Improvements

* Docker support
* Environment variables (.env)
* Automated testing
* CI/CD
* Celery for background tasks

---

## License

This project is intended for learning and portfolio purposes.
