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