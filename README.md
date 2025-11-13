# Rick and Morty
### Requirements:

Endpoint, which returns a random character from the world of Rick and Morty series.
Endpoint gets search_string as an argument and returns a list of all characters who contain the search_string in the name.
On a regular basis, the app downloads data from the external service to the inner DB.
Requests of the implemented API should work with the local DB (take data from DB, not from Rick & Morty API).

### Technologies to use:

Public API: https://rickandmortyapi.com/documentation
Use Celery as a task scheduler for data synchronization for Rick & Morty API.
Python, Django/Flask/FastAPI, ORM, PostgreSQL.

### How to run

- Create venv: `python -m venv venv`
- Activate it: `source venv/bin/activate` (macOS/Linux) `.\venv\Scripts\activate` (для Windows)
- Install requirements: `pip install -r requirements.txt`
- Create new Postgres DB & USER
- Copy .env.sample -> .env and populate with all required data
- Run migrations: `python manage.py migrate`
- Run Redis Server: `docker run -d -p 6379:6379 redis`
- Run celery for tasks handling: `celery -A rick_and_morty worker -l INFO`
- Run celery beat for task scheduling: `celery -A rick_and_morty beat -l INFO --schedule`
- Create schedule for running sync in DB (Ймовірно, це робиться через Celery Beat або Django Admin)
- Run app: `python manage.py runserver`