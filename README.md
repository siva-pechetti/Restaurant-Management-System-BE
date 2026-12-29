# Backend

This is the server of the Restaurant Management System. It is built with Node.js and Express, and it stores its data in PostgreSQL.

Set up the backend first, then the [frontend](../frontend/README.md).

## 1. What you need

| Software | Version | Download |
| -------- | ------- | -------- |
| Node.js (includes npm) | 22.12 or newer (20.19 or newer in version 20 also works) | https://nodejs.org |
| PostgreSQL | 14 or newer | https://www.postgresql.org/download/ |

While installing PostgreSQL, you set a password for the `postgres` user. **Remember this password.** You need it in step 3.

## 2. Install the packages

Open a terminal in the main project folder and run:

```bash
cd backend
npm install
```

Run all the other commands on this page in the `backend` folder too.

## 3. Add your settings (environment variables)

The backend reads its settings from a file named `.env`. Create it by copying the example file.

**Windows**

```bash
copy .env.example .env
```

**Mac or Linux**

```bash
cp .env.example .env
```

Open `.env` in any text editor. Change `DB_PASSWORD` to your PostgreSQL password and save the file. The other values usually stay the same.

| Variable | What it is | Default value |
| -------- | ---------- | ------------- |
| `PORT` | Port of the backend | `5000` |
| `DB_HOST` | Where PostgreSQL runs | `localhost` |
| `DB_PORT` | Port of PostgreSQL | `5432` |
| `DB_USER` | PostgreSQL user name | `postgres` |
| `DB_PASSWORD` | PostgreSQL password | **You must set this** |
| `DB_NAME` | Name of the database | `restaurant_db` |

> Never upload `.env` to GitHub. It contains your password. Git already ignores this file.

## 4. Set up the database

Make sure PostgreSQL is running. Then run:

```bash
npm run setup-db
```

This one command creates the database, creates all the tables, and adds sample data and sign-in accounts. You do not need to create the database yourself, and there are no separate migrations to run.

When it works, the last line is:

```
Database setup complete!
```

You can run this command again at any time. It only adds what is missing and does not delete your data.

**Sign-in accounts**

| Role    | Username  | Password      |
| ------- | --------- | ------------- |
| Owner   | `owner`   | `Owner@123`   |
| Manager | `manager` | `Manager@123` |
| Cashier | `cashier` | `Cashier@123` |

These passwords are for testing only. Change them before real use.

**Optional: add more demo data**

```bash
npm run demo-data
```

This adds more orders, staff, attendance, expenses and inventory, so that every page has something to show. It also adds the accounts `meera`, `priya` and `rohan` (password `Staff@123`). Do not run it on a database with real restaurant data.

## 5. Start the backend

```bash
npm start
```

You should see:

```
Server is running on http://localhost:5000
Connected to PostgreSQL database
```

Keep this terminal open. To stop the backend, press `Ctrl + C`.

**Next:** open a second terminal and [set up the frontend](../frontend/README.md).

## All commands

| Command | What it does |
| ------- | ------------ |
| `npm install` | Installs the packages |
| `npm run setup-db` | Creates the database, tables and sample data |
| `npm run demo-data` | Adds more demo data (optional) |
| `npm start` | Starts the backend |
| `npm run dev` | Starts the backend and restarts it when you change the code |

## Troubleshooting

After you change `.env`, stop the backend and start it again.

| Problem | Solution |
| ------- | -------- |
| `node` or `npm` is not recognized | Install Node.js, then close the terminal and open a new one. |
| Windows PowerShell says "running scripts is disabled on this system" | Use Command Prompt instead, or type `npm.cmd` in place of `npm`. |
| `Cannot find module ...` | Run `npm install` in the `backend` folder. |
| `Missing script` or `Could not read package.json` | You are in the wrong folder. Go to the `backend` folder. |
| `password authentication failed for user "postgres"` | `DB_PASSWORD` in `.env` is wrong. Correct it and try again. |
| `client password must be a string` | `.env` is missing or `DB_PASSWORD` is empty. See step 3. |
| `Database setup failed:` with no reason, or `ECONNREFUSED` | PostgreSQL is not running, or `DB_HOST` / `DB_PORT` is wrong. On Windows, open *Services* and start the one named `postgresql-x64-...`. |
| `database "restaurant_db" does not exist` | Run `npm run setup-db`. |
| `relation "..." does not exist` | Some tables are missing. Run `npm run setup-db`. |
| `psql` is not recognized | You do not need it. `npm run setup-db` does everything. |
| The backend prints "Server is running" but then stops by itself | Port 5000 is probably in use. Close the other program, or change the port (see below). |
| "Route not found" | The backend is running old code. Stop it and start it again. |

**How to change the port**

1. In `.env`, set a new port, for example `PORT=5001`.
2. Tell the frontend about the new port. See [Settings in the frontend README](../frontend/README.md#3-settings-environment-variables).
3. Stop and start both the backend and the frontend.
