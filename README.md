# ASSIGMET-9 — Node/Express ODM lab

Node/Express application (`odm`) demonstrating routing, controllers, and an
object-document mapper with a database connection, plus assignment scratch
files.

## Stack

Node.js, Express, an ODM/driver (see `package.json`), dotenv.

## Getting started

```bash
npm install
cp .env.example .env   # set DB_URI and PORT
npm start
```

## Environment

| Variable   | Description              |
| ---------- | ------------------------ |
| `DB_URI`   | Database connection string |
| `PORT`     | HTTP port                |

## Status

Assignment lab. `node_modules/` is tracked in git and should be ignored/
regenerated. A previous `config/dev.env` existed in history and was deleted in
a later commit; rotate any secrets that were in it.
