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



## Ubuntu/debian

The PostgreSQL Apt Repository supports the current LTS version of Ubuntu/Debian

* Ubuntu
  * 18.04
  * 16.04
* Debian
  * Buster (10.x)
  * Stretch (9.x)
  * Jessie (8.x)

### Command Line Installation

#### Step1

Import the GPG key for PosggreSQL packages

```
sudo apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Add the repository to your system

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'
```

#### Step2

Install PostgreSQL

```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
#for ubuntu 18.04, please use apt install
```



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
