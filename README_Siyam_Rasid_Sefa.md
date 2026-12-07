Siyam Rasid Sefa: Contribution to Collider DB (Team 09)

Name: Siyam Rasid Sefa | ID: 2511384042
Course: CSE311L | File: collider_db_additions_Siyam_Rasid_Sefa.sql

What I added

I added 5 new tables about the people and upkeep around the experiment. The original 7 tables are not changed.

Table	What it stores
researcher	People who work on experiments
experiment	Experiments, each led by a researcher
detector_maintenance	Repair and upkeep jobs on detectors
detector_calibration	Detector readings compared to expected values
analysisresult	Results of analyses on collision events
How they connect
One researcher can lead many experiments.
One researcher can do many maintenance jobs and many analyses.
One detector can have many maintenance and calibration records.
One collision event can have many analysis results.
Sample data

Each table has 500 rows (2,500 total). The data is fake demo data, not real CERN staff.

Setup
Import the base file collider_db.sql first.
Then import my file.

The order matters because my tables link to detector and collisionevent.

Warning: running my script again resets my 5 tables and removes any changes you made. The original 7 tables are safe.

Good to know
You can't delete a researcher that other tables still use. Remove or reassign those rows first.
Credits

This continues Shammi Akter Zihadi's work. Md. Musfiqur Rahman Saikat's tables (trigger, event_trigger, flag_review) build on mine. His flag_review table uses researcher, so import my script before his.
