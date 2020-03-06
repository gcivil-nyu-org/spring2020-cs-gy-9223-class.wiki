# Overview
This doc describes:
- How to install PostgreSQL on macOS / Windows / Ubuntu (Debian-based)
- Additional setup (= Create `mercury` table in PostgreSQL)
- How to run the application with PostgreSQL

# Install
## macOS
- Recommend to use Postgres.app [Click to see instruction](https://postgresapp.com/)
- Please make sure your command line tool works. To check if it works, open your favorite terminal and type:
```
psql --version
```

## Windows
TBA

## Ubuntu/debian
TBA

# Additional step
```
psql -c 'create database mercury;' -U postgres
```
# How to run Mercury with PostgreSQL
- Set environment variable `DATABASE_URL` to `postgres://localhost:5432/mercury`.

## One possible way to do it
```
DATABASE_URL=postgres://localhost:5432/mercury python manage.py runserver
```

## Another way

Put `.env` file at the project root. Inside of the `.env` would be:
```
DATABASE_URL=postgres://localhost:5432/mercury
```

## Note
- You don't have to do it for travis. It's done in `settings.py`
- If you want to run with sqlite, simply put `DATABASE_URL=sqlite://db.sqlite3`
