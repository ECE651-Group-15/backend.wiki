### For PostGreSQL 
- On windows:
  - Download PostgresDB.
  - Start Postgres service via command line or GUI.
    - example (cmd): `postgres -D /usr/local/var/postgres`
  - Run Postgres via command line or GUI.
    - example (cmd): `psql -U postgres`
- On Linux Server: 
  - Use `sudo apt update` to update the package list.
  - Use `sudo apt install postgresql postgresql-contrib` to install PostgreSQL.
  - Use `sudo -i -u postgres` to switch to the postgres user.
  - Use `psql` to open the PostgreSQL prompt.
  - Use `CREATE DATABASE mydatabase;` to create a new database.
  - Use `\l` to list all databases.
  - Use `\c mydatabase` to connect to the new database.
  - use `\q` to quit the PostgreSQL prompt.
  - Use `exit` to exit the postgres user.
  - Use `sudo -u postgres createuser --interactive` to create a new user.
  - Use `\password postgres` to set a password for the `postgres` user.

### How to run the app?
- Clone the repo: `backend`
- If running locally, simply run main class
- Deployment is configured with CI/CD for the server, so there's no need to manually deploy it remotely.
