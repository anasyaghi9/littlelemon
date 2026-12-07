# Little Lemon — Restaurant Backend (Django)

Backend for the Little Lemon restaurant, built with Django and PostgreSQL as part of the Meta Back-End Developer program.

## Features

- `Menu` model: dishes with title, price and inventory
- `Booking` model: table reservations with guest count and date
- Landing page served from Django templates
- Django Admin for managing menu items and bookings

## Tech stack

Python · Django · Django REST Framework · PostgreSQL

## Run locally

```bash
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env           # then set your DB password
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The app reads its settings from environment variables. See [`.env.example`](.env.example) for the full list (`DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, ...).

## Project structure

```
littlelemon/   project settings and URLs
restaurant/    models, views, URLs
templates/     HTML templates
```
