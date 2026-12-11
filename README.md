# Collider DB: Team 09 (CSE311L)

A web app with full **Create, Read, Update, Delete** on a real MySQL database, plus a **live event feed** with a real-time graph.
Event data comes from the CMS dimuon dataset (CERN Open Data, Run2010B).

```
Browser (public/index.html, public/live.html)  ──fetch /api/...──►  Express server (server.js)  ──SQL──►  MySQL (collider_db)
```

## Run it locally

**1. Install:** Node.js (v18+) and MySQL (XAMPP works).

**2. Create the database.** Choose ONE option.

**Option A (recommended): one file, everything included.**
Import `5_collider_db_final_full.sql`. It contains all tables, data, triggers, stored procedures, and the staging table used by the live feed.

**Option B: build it step by step.** Import these four files in this order:
```
collider_db.sql
collider_db_additions_Siyam Rasid Sefa.sql
collider_db_add_saikat.sql
4_collider_db_lab06_automation.sql
```
Note: Option B does not include the live feed (staging table and `sp_add_next_event`). Use Option A for the full demo.

With XAMPP: open phpMyAdmin → Import, one file at a time. Or from a terminal:
```bash
mysql -u root -p < 5_collider_db_final_full.sql
```

**3. Configure the connection.** Copy `.env.example` to `.env` and set your MySQL user and password (XAMPP default: user `root`, empty password).

**4. Start the app:**
```bash
npm install
npm start
```
Open **http://localhost:3000** for the main app, and **http://localhost:3000/live.html** for the live graph.

## What the app does

| Operation | UI | HTTP route | SQL |
|---|---|---|---|
| Create | "+ Add new row" | `POST /api/:table` | `INSERT` |
| Read | table view, search, sort, pages | `GET /api/:table` | `SELECT … WHERE … ORDER BY … LIMIT` |
| Update | "Edit" button | `PUT /api/:table/:id` | `UPDATE … WHERE pk = ?` |
| Delete | "Delete" button | `DELETE /api/:table/:id` | `DELETE … WHERE pk = ?` |

It works on all 16 tables (7 original, 5 from Siyam Rasid Sefa, 3 from Md. Musfiqur Rahman Saikat, plus `collision_energy_audit` from Lab 06). The column list and primary keys are read from the database itself, so the forms always match the schema.

Database rules are shown as readable messages: a bad foreign key, a duplicate email, or deleting a row that other tables still use.

## Live event feed and graph

This part simulates a detector sending new collision events in real time.

1. **Loading the CSV (staging):** the CMS dimuon CSV (10,000 rows) was imported into a staging table, `staging_dimuon`. Events 1 to 1000 were copied into `CollisionEvent` and `EventParticle` with `INSERT ... SELECT`.
2. **Stored procedure `sp_add_next_event()`:** copies the next event from `staging_dimuon` into `CollisionEvent` and `EventParticle`, using `NOW()` as the timestamp.
3. **MySQL event `ev_live_feed`:** the event scheduler calls the procedure every 5 seconds.
4. **Trigger:** if a new event has `total_energy > 50`, the existing trigger sets `is_flagged = 1` and adds a row to `FlaggedEvent`.
5. **API route `GET /api/live/recent`:** returns the total count, flagged count, and the last 60 events.
6. **Page `public/live.html`:** draws energy vs. event ID with Chart.js, refreshes every 3 seconds, and shows flagged events as large red dots above a dashed line at 50.

**Start the feed** (phpMyAdmin → collider_db → SQL):
```sql
SET GLOBAL event_scheduler = ON;
CREATE EVENT ev_live_feed ON SCHEDULE EVERY 5 SECOND DO CALL sp_add_next_event();
```

**Stop the feed:**
```sql
DROP EVENT IF EXISTS ev_live_feed;
```

The event is not saved in the SQL file on purpose, so the feed only runs when you start it.

### Note on the data

The energy and particle values are real CMS measurements. The timestamps are not: events 1 to 1000 have no timestamp (the CSV has none), and events after 1000 get the time they were inserted (`NOW()`). The "live" feed is a replay of real data, not a real detector stream.

## Demo script (15 minutes)

1. **Read:** open `collisionevent`, search, sort by `total_energy`.
2. **Create:** add a `researcher`, then add an `experiment` that uses its ID. Check the rows in phpMyAdmin.
3. **Trigger:** add a `collisionevent` with `total_energy` over 50. The row appears with `is_flagged = 1` and a new row appears in `flaggedevent`.
4. **Update:** edit the experiment's `status`.
5. **Delete:** delete the experiment, then the researcher. Try deleting the researcher first to show the foreign key protection.
6. **Live feed:** open `live.html`, start the feed, watch new points appear and a red flagged dot show up. Stop the feed.

## Files

- `server.js`: backend, all four operations, plus the live route
- `public/index.html`: main frontend
- `public/live.html`: live graph page
- `collider_db.sql`, `collider_db_additions_Siyam Rasid Sefa.sql`, `collider_db_add_saikat.sql`, `4_collider_db_lab06_automation.sql`: database built step by step
- `5_collider_db_final_full.sql`: complete final database in one file
- `legacy-dashboard/`: the earlier read-only browser demo (SQLite in the browser, not connected to MySQL)

## Who did what

- **Siyam Rasid Sefa:** 5 additional tables, web app
- **Md. Musfiqur Rahman Saikat:** 3 additional tables
- **Miss Shammi Akhter Zihadi:** CSV import with staging, live feed (stored procedure + event scheduler), live API route and graph page, final full SQL export, README

## Changes made to the SQL files

- `collider_db.sql`: trigger now writes to `flaggedevent` (lowercase). The old `FlaggedEvent` fails on Linux/Mac/cloud hosts, where table names are case-sensitive.
- `collider_db_add_saikat.sql`: added backticks around the reserved word `trigger`, added missing semicolons, fixed `DROP TABLE flag_event` → `flag_review`, and re-mapped `flag_review.flag_id` to IDs that exist in `flaggedevent` (2 to 55).

## CSE311L Lab 06: Database Automation

The additive Lab 06 extension introduces stored procedures (no-parameter, IN, OUT, IN+OUT, IF/ELSE and a multi-result research report), collision-energy validation triggers, and an update audit trail. It preserves the original INSERT triggers.

### Interactive Lab 06 dashboard

The left sidebar now includes **Lab 06 · Procedures & Triggers**. This panel invokes the MySQL stored procedures through dedicated Express endpoints, demonstrates automatic flagging/negative-energy rejection on event insertion, and displays the update audit log.