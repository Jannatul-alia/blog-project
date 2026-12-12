# Margin — Full-Stack Blog (Django + React)

Django REST API backend + React (Vite) frontend. Full CRUD for blog posts,
token authentication (sign up / log in / log out), owner-only edit and delete,
error handling, and a responsive UI for desktop, tablet and mobile.

## Project structure

```
blog-project/
├── backend/            Django project (original repo + REST API)
│   ├── config/         settings.py, urls.py
│   └── core/
│       ├── models.py       Post model (+ author field)
│       ├── serializers.py  JSON <-> Post conversion, validation
│       ├── api_views.py    CRUD API + auth endpoints
│       ├── permissions.py  only the author can edit/delete
│       ├── urls.py         API routes + original HTML routes
│       └── tests.py        API tests
└── frontend/           React app
    └── src/
        ├── api.js          all API calls (axios)
        ├── context/        login state, toast messages
        ├── components/     Navbar, Spinner, dialogs
        └── pages/          Home, PostDetail, PostForm, Login, Register
```

## Requirements

- Python 3.12 or newer (Django 6 needs it)
- Node.js 18 or newer

## Run the backend (Terminal 1)

```bash
cd backend
python -m venv venv
# Windows:      venv\Scripts\activate
# Mac / Linux:  source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API: http://127.0.0.1:8000/api/

## Run the frontend (Terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## API endpoints

| Method | URL | What it does | Login needed |
|---|---|---|---|
| GET | /api/posts/ | List all posts | No |
| GET | /api/posts/{id}/ | Get one post | No |
| POST | /api/posts/ | Create a post | Yes |
| PUT / PATCH | /api/posts/{id}/ | Update a post | Yes, author only |
| DELETE | /api/posts/{id}/ | Delete a post | Yes, author only |
| POST | /api/auth/register/ | Create account, returns token | No |
| POST | /api/auth/login/ | Log in, returns token | No |
| POST | /api/auth/logout/ | Log out | Yes |
| GET | /api/auth/me/ | Current user | Yes |

Authenticated requests send `Authorization: Token <token>`.

## Backend tests

```bash
cd backend
python manage.py test core
```

## Changes made to the original Django repo

1. Added Django REST Framework, token auth and django-cors-headers.
2. Added an `author` field to `Post` (migration `0002`).
3. Added serializers, API views, permissions and API URLs — the original repo had no API and no update/delete.
4. Set `DEBUG = True` for local development (use `False` in production).
5. The original HTML pages still work at http://127.0.0.1:8000/

## Deploying (live link)

- Backend: Render Web Service (root directory `backend`, build command `./build.sh`,
  start command `gunicorn config.wsgi`) + Render PostgreSQL.
  Environment variables: `PYTHON_VERSION=3.12.8`, `SECRET_KEY`, `DEBUG=False`,
  `DATABASE_URL`, `FRONTEND_URL` (your Vercel address, no trailing slash).
- Frontend: Vercel (root directory `frontend`, framework Vite).
  Environment variable: `VITE_API_URL=https://<your-render-app>.onrender.com/api`.
