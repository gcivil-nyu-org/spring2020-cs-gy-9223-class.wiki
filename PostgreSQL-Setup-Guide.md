# TL;DR

This document describes how to:
1. Install PostgreSQL on [macOS](#macos) / [Windows](#windows) / [Ubuntu (Debian-based)](#ubuntudebian)
2. [Create `mercury` table in PostgreSQL database](#create-mercury-table-in-the-database)
3. [Connect the program to PostgreSQL server](#connect-the-program-to-postgresql-server)
4. [Migrate the database](#migrate-the-database)

#### Note
- You don't have to set up database for Travis CI. It's done in `settings.py`.
- This project currently do not support SQLite, as certain components relies on features that are specific to PostgreSQL.


# Install

## macOS
- We recommend to use Postgres.app [Click to see instruction](https://postgresapp.com/)
- After installation, verify the PostgreSQL command line tool works. To check this, open your favorite terminal and type:
```
psql --version
```


## Windows

#### Step 1:
Go to [this link](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads/) and download whichever version you wish to choose (under the “Windows” Column). The minimum PostgreSQL version is 1X.X.

#### Step 2:
Use the .exe to install PostgreSQL like any other windows software. Stick to defaults. Make sure to remember the password you enter on the password for superuser screen of the installation as you’ll need it later on.

#### Step 3:
A quick way to verify the installation is mentioned [here:](https://www.postgresqltutorial.com/install-postgresql/)
The above is also a great guide that shows the step-by-step installation procedure.
Your setup after all this is completed and everything should be working.

### Possible hurdles:
If you face any password authentication errors use tips mentioned [here](https://stackoverflow.com/questions/14564644/postgres-password-authentication-fails?rq=1) or if nothing else works, change ```md5``` to ```trust``` in ```hba_conf``` file (search for this filename on your Windows Machine). Treat this as a last resort though.


## Ubuntu/Debian

The PostgreSQL Apt Repository supports these current LTS versions of Ubuntu:

* Ubuntu
  * 18.04
  * 16.04

### Command Line Installation

#### Step1:

Import the GPG key for PostgreSQL packages

```
sudo apt install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Add the repository to your system

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'
```

#### Step2:

Install PostgreSQL

```
sudo apt update
sudo apt install postgresql postgresql-contrib
```


# Create `mercury` table in the database

In the project settings (`settings.py`), we name our default database as `mercury`. This step creates this database in PostgresSQL server.

```
psql -c 'create database mercury;' -U postgres
```


# Connect the program to PostgreSQL server

Configuration of database server can vary on each computer. In this section, we present a default set up to connect this application to a local PostgresSQL server, by setting the environment variable `DATABASE_URL`.

Create a file named `.env` under the project root, if it does not exist. In the default settings, this file is ignored by git, so it stays on the machine.
```
touch .env
```
Add the following line to the end of the file:
```
DATABASE_URL=postgres://localhost:5432/mercury
```
**For Windows users**, if having problems, try setting the line to:
```
DATABASE_URL=postgres://postgres@localhost:5432/mercury
```

Alternatively, you can specify database server during launch*:

```
DATABASE_URL=postgres://localhost:5432/mercury python manage.py runserver
```

*: Make sure to migrate the tables after connected to a new database.

# Migrate the database

As you would normally do with Django, but you don't need to know that:
```
python manage.py migrate`
```
Now, the database will be ready.