# PayPals

A Django web app for splitting shared expenses with friends: add friends, create groups, log who paid for what, and see who owes whom.

Built as a team project (2023) by GitHub users tanmayhinge, jaitlimaye and belwalrahul.

## Tech

- Python 3.12, Django 5.2, Django REST Framework
- PostgreSQL in deployment, SQLite for local development
- Docker

## Run locally

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000.

## Configuration

Settings are read from environment variables. See `.env.example`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | dev-only value | Secret key. Always set this in deployment. |
| `DJANGO_DEBUG` | `True` | Set to `False` in deployment. |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | Comma-separated host names. |
| `DB_HOST` | unset | When set, PostgreSQL is used instead of SQLite. |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_PORT` | `paypals`, `postgres`, empty, `5432` | PostgreSQL connection. |

## Docker

```bash
docker build -t paypals .
docker run -p 80:80 --env-file .env paypals
```
