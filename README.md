# Django Book API

A simple REST API built with Django REST Framework to manage books.

## Endpoints

- `GET /api/books/` – List all books
- `POST /api/books/` – Create a new book

## Setup

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

