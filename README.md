# 📝 NoteApp — Django + React

A full-stack note-taking web application built with **Django REST Framework** on the backend and **React + Vite** on the frontend. Users can register, log in, and manage personal notes with categories, tags, and pin functionality.

---

## 🚀 Features

- **User Authentication** — Register, login, and logout with JWT (access + refresh tokens)
- **Note Management** — Create, read, update, and delete personal notes
- **Pin Notes** — Pin important notes to keep them at the top
- **Categories** — Organize notes by Work, Personal, Ideas, Important, Daily Work, or Miscellaneous
- **Tags** — Add custom tags to notes for better organization
- **Search** — Full-text search across note title, description, and category
- **Token Auto-Refresh** — Access tokens rotate silently; blacklisted on logout
- **CORS Configured** — Ready for local frontend-backend development

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Python 3.13 | Runtime |
| Django 5.1 | Web framework |
| Django REST Framework | REST API |
| SimpleJWT | JWT authentication with token blacklisting |
| django-cors-headers | Cross-origin request handling |
| SQLite | Default database (dev) |

### Frontend
| Technology | Purpose |
|---|---|
| React 19 | UI library |
| Vite 6 | Build tool & dev server |
| React Router DOM v7 | Client-side routing |
| Redux Toolkit + React Redux | Global state management |
| Axios | HTTP client |
| Tailwind CSS v4 | Utility-first styling |
| React Icons | Icon library |
| React Modal | Modal dialogs |
| React Spinners | Loading indicators |

---

## 📁 Project Structure

```
noteapp-django-react/
├── backend/
│   ├── backend/              # Django project config (settings, urls, wsgi)
│   ├── notes/                # Notes app (models, views, serializers, urls)
│   ├── users/                # Users app (custom auth, JWT, serializers)
│   ├── manage.py
│   ├── requirements.txt
│   └── runtime.txt
└── frontend/
    ├── src/
    │   ├── components/       # Reusable UI components (Cards, Inputs, Navbar, etc.)
    │   ├── pages/            # Page components (Home, Login, Register, NotFound)
    │   ├── redux/            # Redux store
    │   └── utils/            # Axios instance, constants, helpers
    ├── package.json
    └── vite.config.js
```

---

## ⚙️ Prerequisites

- **Python** 3.13+
- **Node.js** 18+ and **npm**
- **Git**

---

## 🏃 Running the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/noteapp-django-react.git
cd noteapp-django-react
```

---

### 2. Backend Setup

```bash
cd backend
```

**Create and activate a virtual environment:**

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

**Install dependencies:**

```bash
pip install -r requirements.txt
```

**Apply migrations:**

```bash
python manage.py migrate
```

**Create a superuser (optional — for Django Admin access):**

```bash
python manage.py createsuperuser
```

**Start the development server:**

```bash
python manage.py runserver 7070
```

The backend will be available at `http://localhost:7070`.

---

### 3. Frontend Setup

Open a new terminal window:

```bash
cd frontend
```

**Install dependencies:**

```bash
npm install
```

**Start the development server:**

```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`.

---

## 🔌 API Endpoints

### Authentication — `/api/auth/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register/` | Register a new user | No |
| POST | `/api/auth/login/` | Login and receive JWT tokens | No |
| POST | `/api/auth/logout/` | Logout and blacklist refresh token | Yes |
| GET | `/api/auth/get-user/` | Get current user profile | Yes |
| POST | `/api/token/refresh/` | Refresh access token | No |

### Notes — `/api/v1/notes/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/notes/` | List all notes for current user | Yes |
| POST | `/api/v1/notes/add-note/` | Create a new note | Yes |
| GET | `/api/v1/notes/<id>/` | Get a specific note | Yes |
| PATCH | `/api/v1/notes/update/<id>/` | Update a note | Yes |
| DELETE | `/api/v1/notes/delete/<id>/` | Delete a note | Yes |
| PATCH | `/api/v1/notes/pin-note/<id>/` | Toggle pin on a note | Yes |
| GET | `/api/v1/notes/search-notes/?query=<term>` | Search notes | Yes |

---

## 🗂️ Note Model Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Note title (max 250 chars) |
| `description` | text | Note body |
| `category` | choice | Work / Personal / Ideas / Important / Daily Work / Miscellaneous |
| `ispinned` | boolean | Whether the note is pinned (default: false) |
| `tags` | string | Comma-separated tags (max 300 chars) |
| `created_at` | datetime | Auto-set on creation |
| `updated_at` | datetime | Auto-updated on save |

---

## 🔐 Authentication Flow

1. Register or login to receive `access` and `refresh` JWT tokens.
2. Include the access token in every request header: `Authorization: Bearer <access_token>`.
3. Access tokens expire after **15 minutes**; use the refresh endpoint to get a new one.
4. Refresh tokens expire after **24 hours** and rotate on every use (old tokens are blacklisted).
5. On logout, the refresh token is blacklisted immediately.

---

## 🌐 Frontend Routes

| Path | Component | Description |
|------|-----------|-------------|
| `/` | Home | Dashboard with all notes |
| `/dashboard` | Home | Alias for dashboard |
| `/login` | Login | Login page |
| `/register` | Register | Registration page |
| `/profile/:username` | ProfilePageCard | User profile page |
| `*` | NotFound | 404 page |

---

## 🏗️ Building for Production

### Backend

```bash
cd backend
python manage.py collectstatic
```

For production deployment, switch from SQLite to PostgreSQL and set `DEBUG=False` in `settings.py`. A `Procfile` is included for Heroku-style deployments.

### Frontend

```bash
cd frontend
npm run build
```

The production build will be output to `frontend/dist/`.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is open-source. Feel free to use and modify it for your own projects.
