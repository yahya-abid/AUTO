# AUTO — Car Rental Coursework Snapshot

Earlier public snapshot of the car-rental coursework. The application groups pages by client, employee and administrator role. See [Car Rental Management System](https://github.com/yahya-abid/locatio-web) for the preferred portfolio link.

**Status:** Historical coursework snapshot. Local use only after configuration and safety checks.

## Stack and architecture

PHP, MySQL via mysqli, HTML/CSS and JavaScript. The root entry point and role folders call shared code in `includes/`. Database connection and URL settings live in `config/`. `data/db.sql` creates/selects the database. `data/samples.sql` contains optional development data.

## Local setup

Install PHP with mysqli and MySQL. Use an isolated local DB and import `data/db.sql`, then optional sample data. Set local connection values in `config/database.php`. Update `BASE_URL` and `BASE_PATH` in `config/paths.php` and map them to the actual project directory in a loopback-only PHP server. The checked-in paths assume a `car-rental-website` subdirectory. Restrict access to internal directories before serving the project. Setup was checked against code and SQL. A verified browser run or screenshot is pending.

## Contribution and provenance

This is associated with Yahya Abid’s car-rental coursework. The sole visible import uses a local Git identity, so the project is presented jointly with the later rental snapshot, without individual feature attribution.
