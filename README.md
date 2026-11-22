# Sagana V — Django Full-Stack Portfolio

A responsive portfolio website powered by **Python, Django and SQLite**.

## Features
- Responsive portfolio frontend (About, Skills, Projects, Achievements, Contact)
- Django views serving the portfolio and JSON REST-style endpoints
- `GET /api/health/` — backend health check
- `GET /api/projects/` — projects data
- `POST /api/contact/` — validates and stores contact messages
- SQLite database via Django ORM
- Django admin for viewing saved contact messages
- CSRF protection and lightweight contact-form rate limiting
- Original project demonstration videos included

## Requirements
- Python 3.10+
- pip

## Run locally (Windows PowerShell)
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000

## Run locally (macOS / Linux)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000

## Admin
Visit http://127.0.0.1:8000/admin/ and sign in with the superuser you created. Contact submissions appear under **Contact messages**.

## API examples
```bash
curl http://127.0.0.1:8000/api/health/
curl http://127.0.0.1:8000/api/projects/
```
The contact endpoint expects JSON fields `name`, `email`, and `message`. It is CSRF protected; the website form handles the CSRF token automatically.

## Before deployment
- Set a strong `SECRET_KEY` through an environment variable and set `DEBUG = False`.
- Configure `ALLOWED_HOSTS` for your deployed domain.
- Configure HTTPS, secure cookies and a production-grade cache for rate limiting.
- Run `python manage.py collectstatic`.
- Use persistent storage for SQLite or switch to PostgreSQL for production.
- Verify all education, award, symposium and certification details.
- Keep only skills you can confidently explain in an interview.
- Add a professional email address and GitHub/project links when available; no contact email has been invented.

This package is ready to run locally. It is not hosted publicly yet.
