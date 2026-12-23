# FastAPI Practice: Shipment CRUD API

A small shipment tracking API I built while working through Packt's FastAPI course. It starts as bare dict backed routes and, commit by commit, grows into a proper layered app: Pydantic validation, then SQLModel on Postgres, then an async service layer wired up with dependency injection. If you want to see the "why" behind a piece of code and not just the final version, the git history is written to be read. Each commit is one deliberate step in that progression.

## Stack

- [FastAPI](https://fastapi.tiangolo.com/) with [Scalar](https://github.com/scalar/scalar) for interactive API docs
- [SQLModel](https://sqlmodel.tiangolo.com/) over async [SQLAlchemy](https://www.sqlalchemy.org/) (`asyncpg` driver)
- PostgreSQL
- [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) for config
- [uv](https://docs.astral.sh/uv/) for dependency and project management, Python 3.13

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/shipment/{id}` | Get one shipment, 404 if it does not exist |
| POST | `/shipment/` | Create a shipment, returns 201 |
| PATCH | `/shipment/{id}` | Partial update, only the fields you send are changed |
| DELETE | `/shipment/{id}` | Delete a shipment |

A shipment has `content`, `weight` (validated to be more than 1 and at most 25), `destination`, `status` (`placed`, `in_transit`, `out_for_delivery`, `delivered`) and `estimated_delivery`.

## Project layout

```
main.py                    app entry point, lifespan handler, Scalar docs route
api/
  router.py                /shipment routes (GET, POST, PATCH, DELETE)
  dependencies.py          SessionDep to ServiceDep dependency chain
  schemas/shipment.py      request and response Pydantic models
database/
  models.py                SQLModel Shipment table and ShipmentStatus enum
  session.py               async engine, sessionmaker, get_session
services/
  shipment.py              ShipmentService, the actual CRUD logic
config.py                  Postgres settings, read from .env
sql.py, test.py            earlier scratch and practice versions, kept for reference
FastAPI.ipynb              course notes as a running notebook of snippets
Module 9_10.docx           typed notes for the async and Postgres modules
FastAPI Course-1 Notes.pdf the notebook and docx compiled into one PDF
```

## Running it locally

Requires [uv](https://docs.astral.sh/uv/) and a running PostgreSQL instance.

Create a `.env` file in the project root (it is git ignored) with these settings:

```
POSTGRES_SERVER=
POSTGRES_PORT=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
```

The database named in `POSTGRES_DB` must already exist. The app creates its own tables on startup through the lifespan handler in `main.py`, so no migrations are needed.

```bash
uv sync
uv run fastapi dev main.py
```

Then open http://127.0.0.1:8000/docs (Swagger) or http://127.0.0.1:8000/scalar (Scalar).

## Course notes

`FastAPI Course-1 Notes.pdf` is the full set of notes from this course. It walks through everything from basic routes and Pydantic models up to async SQLAlchemy, dependency injection, and the service layer pattern used in this repo. `FastAPI.ipynb` and `Module 9_10.docx` are its two source files.
