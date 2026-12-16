# TaskBoard

A full-stack task management app built with Django REST Framework and React/TypeScript. Organize work into projects, manage tasks with priorities and statuses, and track progress through project summaries.

---

## Tech Stack

**Backend**
- Python / Django 6
- Django REST Framework
- django-cors-headers
- SQLite (development)
- python-dotenv

**Frontend**
- React 19 / TypeScript
- Vite
- React Router DOM
- Axios
- Tailwind CSS

---

## Features

- Create, edit, and delete projects
- Create, edit, and delete tasks per project
- Filter tasks by status and priority
- Paginated project and task lists
- Project summary with task status breakdown
- Done tasks visually grayed out and sorted to the bottom

---

## Project Structure

```
TaskBoard/
├── Backend/
│   ├── core/              # Django project settings and root URLs
│   └── taskboard/         # Main app — models, views, serializers, URLs
├── Frontend/
│   └── src/
│       ├── api/           # Axios client
│       ├── components/    # ProjectForm, TaskForm
│       ├── pages/         # Dashboard, ProjectTasks, Summary
│       └── types/         # TypeScript interfaces
```

---

## API Endpoints

All endpoints are prefixed with `/api/v1/`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST | `/projects/` | List all projects / create a project |
| GET, PUT, DELETE | `/projects/<id>/` | Retrieve, update, or delete a project |
| GET | `/projects/<id>/summary/` | Project summary with task status counts |
| GET, POST | `/tasks/` | List tasks (filterable) / create a task |
| PUT, PATCH, DELETE | `/tasks/<id>/` | Update or delete a task |

**Task query params:** `?project=<id>`, `?status=<todo\|in_progress\|done>`, `?priority=<low\|medium\|high>`

---

## Getting Started

### Backend

```bash
cd Backend
python -m venv myvenv
source myvenv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the `Backend/` directory:
```
SECRET_KEY=your_secret_key
DEBUG=True
```

```bash
python manage.py migrate
python manage.py runserver
```

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

---

## Data Models

**Project**
- `name` — string
- `description` — text (optional)
- `created_at` — datetime

**Task**
- `project` — FK to Project
- `title` — string
- `description` — text (optional)
- `due_date` — datetime
- `status` — `todo` | `in_progress` | `done`
- `priority` — `low` | `medium` | `high`
- `created_at` — datetime
