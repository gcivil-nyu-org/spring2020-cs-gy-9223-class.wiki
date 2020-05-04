## TL;DR

This document describes how to:
1. Install PostgreSQL on [macOS](#macos) / [Windows](#windows) / [Ubuntu (Debian-based)](#ubuntudebian)
2. Use PostgreSQL in this program: jump to [section](#use-postgresql-in-this-program)

#### Note
- You don't have to set up database for Travis CI. It's done in `settings.py`.
- This project currently does not support SQLite, as certain components relies on features that are specific to PostgreSQL.


# Install

## macOS
- We recommend to use Postgres.app. [Click to see instruction](https://postgresapp.com/).
- After installation, verify the PostgreSQL command line tool works. To check this, open your favorite terminal and type:
```
psql --version
```


## Windows

#### Step 1:
Go to [this link](http://www.enterprisedb.com/thank-you-downloading-postgresql?cid=48) and download will begin automatically. The PostgreSQL version will be 12.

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


## RPM_based Linux
Install postgresql
```
# dnf is yum's successor. In Fedora31/32, you can still use yum as package manager
sudo dnf install postgresql-server postgresql-contrib
```

Start postgresql
```
sudo /usr/bin/postgresql-setup --initdb --unit postgresql
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

Create mercury table in postgresql
```
sudo -u postgres psql postgres

# In postgresql CLI
create database mercury;
```

# Use PostgreSQL in this program

Run the setup script
```
scripts/setup.sh
```

In case you failed, edit the `.env` file at the project root to reflect your environments. Please refer to the following possible form of valid `.env` files for more information.

## Examples of valid `.env` file
```
DB=postgres          
```

```
DB=postgres
DB_USER=postgres
DB_HOST=localhost
DB_PORT=5432
```

```
DB=postgres
DB_USER=your-db-username
DB_PASSWORD=your-db-password
```

```
DATABASE_URL=postgres://postgres@localhost:5432/mercury
```

```
DATABASE_URL=postgres://localhost/mercury
```

## What `scripts/setup.sh` does
- Create `mercury` table in the database if needed
- migration
- For more information, see [scripts/setup.sh](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/blob/master/scripts/setup.sh#L79)