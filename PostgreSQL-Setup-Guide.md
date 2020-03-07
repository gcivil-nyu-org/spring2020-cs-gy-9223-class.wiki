# Overview
This document describes how to:
- Install PostgreSQL on [macOS](#macos) / [Windows](#windows) / [Ubuntu (Debian-based)](#ubuntudebian)
- [Setup `mercury` table in PostgreSQL database](#setup-mercury-table-in-the-database)
- [Connect the program to PostgreSQL server](#connect-the-program-to-postgresql-server)

# Install

## macOS
- We recommend to use Postgres.app [Click to see instruction](https://postgresapp.com/)
- Please make sure your PostgreSQL command line tool works. To check if it works, open your favorite terminal and type:
```
psql --version
```


## Windows

#### Step 1:
Go to [this link](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads/) and download whichever version you wish to choose (under the “Windows” Column).

#### Step 2:
Use the .exe to install it like any other windows software. Stick to defaults. Make sure to remember the password you enter on the password for superuser screen of the installation as you’ll need it later on.

#### Step 3:
A quick way to verify the installation is mentioned [here:](https://www.postgresqltutorial.com/install-postgresql/)
The above is also a great guide that shows the step-by-step installation procedure.
Your setup after all this is completed and everything should be working.

### Possible hurdles:
If you face any password authentication errors use tips mentioned [here](https://stackoverflow.com/questions/14564644/postgres-password-authentication-fails?rq=1) or if nothing else works, change ```md5``` to ```trust``` in ```hba_conf``` file (search for this filename on your Windows Machine). Treat this as a last resort though.


## Ubuntu/Debian

The PostgreSQL Apt Repository supports these current LTS versions of Ubuntu

* Ubuntu
  * 18.04
  * 16.04

### Command Line Installation

#### Step1:

Import the GPG key for PostgreSQL packages

```
sudo apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Add the repository to your system

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'
```

#### Step2:

Install PostgreSQL

```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
#for ubuntu 18.04, please use apt install
```



# Setup `mercury` table in the database

In the project settings (`settings.py`), we name our default database as `mercury`. Now we will create this database in PostgresSQL server.

```
psql -c 'create database mercury;' -U postgres
```


# Connect the program to PostgreSQL server

Configuration of database server can vary on each computer. In this section, we present a default set up to connect this application to a local PostgresSQL server, by setting the environment variable `DATABASE_URL`.

Create a file named `.env` under the project root. Add the following line to the end of the file:
```
DATABASE_URL=postgres://localhost:5432/mercury
```

Alternatively, you can specify database server during launch:

```
DATABASE_URL=postgres://localhost:5432/mercury python manage.py runserver
```

## Note
- You don't have to set up database for Travis CI. It's done in `settings.py`.
- If you want to run with sqlite, simply set `DATABASE_URL=sqlite://db.sqlite3`.
