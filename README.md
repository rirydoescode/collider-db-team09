# Collider DB: Team 09 (CSE311L)

A web app with full **Create, Read, Update, Delete** on a real MySQL database, plus a **live event feed** with a real-time graph.
Event data comes from the CMS dimuon dataset (CERN Open Data, Run2010B).

```
Browser (public/index.html)  ──fetch /api/...──►  Express server (server.js)  ──SQL──►  MySQL (collider_db)
```

## Team 09

| Name | Student ID |
|---|---|
| Siyam Rasid Sefa | 2511384042 |
| Shammi Akhter Zihadi | 2511122042 |
| Farhad Tunam | 2411316025 |
| Md. Musfiqur Rahman Saikat | 2423554042 |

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
Open **http://localhost:3000** and click **Start Project**.

## What the app does

| Operation | UI | HTTP route | SQL |
|---|---|---|---|
| Create | "+ Add new row" | `POST /api/:table` | `INSERT` |
| Read | table view, search, sort, pages | `GET /api/:table` | `SELECT … WHERE … ORDER BY … LIMIT` |
| Update | "Edit" button | `PUT /api/:table/:id` | `UPDATE … WHERE pk = ?` |
| Delete | "Delete" button | `DELETE /api/:table/:id` | `DELETE … WHERE pk = ?` |

It works on all 16 tables: 7 original tables from Shammi Akhter Zihadi, 5 from Siyam Rasid Sefa, 3 from Md. Musfiqur Rahman Saikat, plus `collision_energy_audit` from Lab 06. The column list and primary keys are read from the database itself, so the forms always match the schema.

Database rules are shown as readable messages: a bad foreign key, a duplicate email, or deleting a row that other tables still use.

## Live event feed and graph

This part simulates a detector sending new collision events in real time.

1. **Loading the CSV (staging):** the CMS dimuon CSV (10,000 rows) was imported into a staging table, `staging_dimuon`. Events 1 to 1000 were copied into `CollisionEvent` and `EventParticle` with `INSERT ... SELECT`.
2. **Stored procedure `sp_add_next_event()`:** copies the next event from `staging_dimuon` into `CollisionEvent` and `EventParticle`, using `NOW()` as the timestamp.
3. **MySQL event `ev_live_feed`:** the event scheduler calls the procedure every 5 seconds.
4. **Trigger:** if a new event has `total_energy > 50`, the existing trigger sets `is_flagged = 1` and adds a row to `FlaggedEvent`.
5. **API routes:**
   - `GET /api/live/recent`: total count, flagged count, and the last 60 events
   - `GET /api/live/status`: whether the feed is running
   - `POST /api/live/start`: turns on the event scheduler and creates `ev_live_feed`
   - `POST /api/live/stop`: drops `ev_live_feed`
6. **"Live Feed · Graph" view** (sidebar of the main app): **Start / Stop** buttons, energy vs. event ID drawn with Chart.js, refreshing every 3 seconds. Flagged events show as large red dots above a dashed line at 50 GeV.

The buttons run the same SQL you could type in phpMyAdmin:
```sql
-- start
SET GLOBAL event_scheduler = ON;
CREATE EVENT ev_live_feed ON SCHEDULE EVERY 5 SECOND DO CALL sp_add_next_event();
-- stop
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
6. **Live feed:** open **Live Feed · Graph**, click **Start live feed**, watch new points appear and a red flagged dot show up, then click **Stop live feed**.

## Files

- `server.js`: backend, all four operations, Lab 06 routes, and live feed routes
- `public/index.html`: main frontend (CRUD, Lab 06 panel, Live Feed view)
- `public/live.html`: standalone version of the live graph
- `collider_db.sql`: the original database (7 core tables)
- `collider_db_additions_Siyam Rasid Sefa.sql`, `collider_db_add_saikat.sql`, `4_collider_db_lab06_automation.sql`: extensions built on top of it
- `5_collider_db_final_full.sql`: complete final database in one file
- `legacy-dashboard/`: the earlier read-only browser demo (SQLite in the browser, not connected to MySQL)

## Who did what

- **Miss Shammi Akhter Zihadi:** original database design (`collider_db.sql`, the 7 core tables), CSV import with staging, live feed (stored procedure + event scheduler), live API routes, Live Feed view with start/stop buttons, final full SQL export, README
- **Siyam Rasid Sefa:** 5 additional tables, web app
- **Md. Musfiqur Rahman Saikat:** 3 additional tables
- **Farhad Tunam:** team member

## Changes made to the SQL files

- `collider_db.sql`: trigger now writes to `flaggedevent` (lowercase). The old `FlaggedEvent` fails on Linux/Mac/cloud hosts, where table names are case-sensitive.
- `collider_db_add_saikat.sql`: added backticks around the reserved word `trigger`, added missing semicolons, fixed `DROP TABLE flag_event` → `flag_review`, and re-mapped `flag_review.flag_id` to IDs that exist in `flaggedevent` (2 to 55).

## CSE311L Lab 06: Database Automation

The additive Lab 06 extension introduces stored procedures (no-parameter, IN, OUT, IN+OUT, IF/ELSE and a multi-result research report), collision-energy validation triggers, and an update audit trail. It preserves the original INSERT triggers.

### Interactive Lab 06 dashboard

The left sidebar includes **Lab 06 · Procedures & Triggers**. This panel invokes the MySQL stored procedures through dedicated Express endpoints, demonstrates automatic flagging/negative-energy rejection on event insertion, and displays the update audit log.