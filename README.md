<div align="center">

# Newspaper

*A Django news portal with role-based accounts, a public post feed, and a REST API.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-ff1709?style=for-the-badge&logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![License: not specified](https://img.shields.io/badge/License-not%20specified-lightgrey?style=for-the-badge)
![Last commit](https://img.shields.io/github/last-commit/zhumzhumay/newspaper?style=for-the-badge)

</div>

> **Homework project.** A news-portal assignment («Новостной портал») written to practice Python, Django, and Django REST Framework.

## 📖 About

Newspaper is a small news site and REST API. Visitors browse posts on a public homepage that groups stories into regular news, urgent news, and news of the day. Editors sign in to publish a post with a title, text, article author, type, and image, and Django admin (themed with Jazzmin) manages users and posts.

Accounts use a custom user model with three roles: superuser, news editor, and reader. The API covers users, posts, and JWT tokens. Interface strings are written in Russian, with an English gettext catalog beside them. The default language is Russian.

## ✨ Features

- Public homepage that loads posts from the API and splits them into three tabs: regular, urgent, and news of the day.
- Post cards with image, title, article author, date, and expandable text.
- Session sign-in. A news editor is sent to the new-post form, any other successful login returns to the homepage, and unknown credentials open an error page.
- New-post form with title, text, news type, article author, and an image upload.
- Custom user with three roles: superuser («Суперпользователь»), news editor («Новостной редактор»), and reader («Читатель»).
- Three news types: urgent («СРОЧНАЯ НОВОСТЬ»), news of the day («НОВОСТЬ ДНЯ»), and regular («ОБЫЧНАЯ»).
- Django admin for users and posts, themed with Jazzmin.
- REST API for users and posts, with limit/offset pagination (page size 100).
- JWT obtain and refresh routes. The obtain serializer adds the user id and username and rejects inactive users.
- Role-checked GET endpoints: editors and superusers on `/editor/get/`, and readers, editors, and superusers on `/reader/get/`.
- OpenAPI schema, Swagger UI, and ReDoc.
- Russian interface copy, plus English translations in `locale/en`.

## 🛠 Tech Stack

| Technology | Where it shows up |
| --- | --- |
| Python 3.10 | Application language. Recorded in `newsvenv/pyvenv.cfg`. |
| Django | Web framework. `newssite/settings.py` was generated with Django 4.1. |
| Django REST Framework | `/api/user/` and `/api/post/`, pagination, and the browsable API. |
| djangorestframework-simplejwt | JWT authentication. Routes: `/token/` and `/token/refresh/`. |
| drf-spectacular | OpenAPI schema, Swagger UI, and ReDoc. |
| django-jazzmin | Admin theme, listed in `INSTALLED_APPS`. |
| django-filter | Named in `requirements.txt` and set as a DRF filter backend. |
| django-rest-swagger | Installed app. The schema pages in `newssite/urls.py` are served by drf-spectacular. |
| django-bootstrap5 | Named in `requirements.txt`. Templates load Bootstrap from static CSS and the Bootstrap CDN. |
| Pillow | Image uploads on `Post.image`. |
| Bootstrap and jQuery | Pages in `blog/templates/`. |
| SQLite | Database file `db.newspaper`. |
| gettext | Catalogs in `locale/ru` and `locale/en`. `LANGUAGE_CODE` is `ru`. |

`requirements.txt` lists package names and does not pin versions.

## 📁 Project Structure

```text
.
├── blog/                     # News app: models, API, forms, templates
│   ├── migrations/           # Schema history for users and posts
│   ├── static/               # Bootstrap, site CSS, and main.js
│   ├── templates/            # Homepage, sign-in, new post, and error page
│   ├── admin.py              # Registers User and Post in the admin
│   ├── models.py             # User roles and post types
│   ├── serializers.py        # User, post, and JWT serializers
│   ├── urls.py               # Site pages and API routes
│   └── views.py              # Page views and API viewsets
├── locale/                   # gettext catalogs
│   ├── en/LC_MESSAGES/       # English translations
│   └── ru/LC_MESSAGES/       # Russian translations
├── media/                    # Uploaded post images
├── newssite/                 # Django project package
│   ├── settings.py           # Settings, REST framework, SQLite, i18n
│   ├── urls.py               # Admin, blog routes, and OpenAPI views
│   ├── asgi.py
│   └── wsgi.py
├── static/                   # Collected static files (admin, Jazzmin, DRF, Swagger)
├── db.newspaper              # SQLite database
├── manage.py                 # Django entry point
├── notes.txt                 # Original assignment checklist
└── requirements.txt          # Python dependencies
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 (the version recorded in `newsvenv/pyvenv.cfg`)
- pip

`newsvenv/` is a Windows virtual environment whose `pyvenv.cfg` points at `E:\Programs\python`. Create a new environment for local work.

### Installation

```bash
git clone https://github.com/zhumzhumay/newspaper.git
cd newspaper
python -m venv .venv
```

```bash
# Windows
.venv\Scripts\activate

# macOS and Linux
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

There is no environment file. Settings live in `newssite/settings.py`, and the database path is `db.newspaper` in the project root.

To open Django admin, create a staff account and sign in at `http://127.0.0.1:8000/admin/`:

```bash
python manage.py createsuperuser
```

## 💡 Usage

The development server listens on `http://127.0.0.1:8000/`. The homepage script requests posts from that same address (`/api/post/`).

### Site

| Page | Purpose |
| --- | --- |
| `/` | Homepage. Tabs for regular, urgent, and news-of-the-day posts. |
| `/signin/` | Username and password form. |
| `/post/new/` | Create a post (title, text, type, article author, image). |
| `/error/` | Shown when sign-in fails. |
| `/admin/` | Jazzmin admin for users and posts. |

Sign-in behavior is defined in `blog/views.py`:

- Role `2` (news editor) is redirected to `/post/new/`.
- Any other successful login is redirected to `/`.
- Unknown credentials are redirected to `/error/`.

Role values on `User`: `1` superuser, `2` news editor, `3` reader (the default).

News types on `Post`: `1` urgent, `2` news of the day, `3` regular (the default).

### API

API authentication is JWT (`rest_framework_simplejwt`). The sign-in page uses a Django session and does not issue a token.

```bash
curl http://127.0.0.1:8000/api/post/
```

The post list is paginated (`count`, `results`, page size 100). Each post includes `id`, `image`, `title`, `text`, `text_author`, `date_time`, `type`, `type_name`, and `user_info`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET, POST, PUT, PATCH, DELETE | `/api/post/` | Post viewset. |
| GET, POST, PUT, PATCH, DELETE | `/api/user/` | User viewset. Responses include `username` and `role`. |
| POST | `/token/` | Obtain a JWT from `username` and `password`. Adds `id` and `username`. Inactive users are rejected. |
| POST | `/token/refresh/` | Refresh route. The serializer reads `user.blocked`; the `User` model has `is_active` and no `blocked` field. |
| GET | `/editor/get/` | Success message for a news editor or superuser. Send `Authorization: Bearer <token>`. |
| GET | `/reader/get/` | Success message for a reader, editor, or superuser. Send `Authorization: Bearer <token>`. |
| GET | `/api/schema/` | OpenAPI schema. |
| GET | `/api/schema/swagger-ui/` | Swagger UI. |
| GET | `/api/schema/redoc/` | ReDoc. |

Schema title in settings: `Aiman Django Project API`, version `1.0.0`.

## 🤝 Contributing

Issues and pull requests are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Commit with a clear message.
4. Open a pull request.

## 📄 License

No license has been chosen yet, so all rights are reserved by default. A `LICENSE` file may be added later.

## 👤 Author

**Aiman Zhumabayeva** — [github.com/zhumzhumay](https://github.com/zhumzhumay)
