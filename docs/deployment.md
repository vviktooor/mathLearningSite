<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/deployment.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Deployment: mathLearningSite

Author: WR · [Back to README](../README.md)

## Requirements and dependencies

- PHP 8.1 or newer with `pdo_mysql`.
- MariaDB or MySQL with one database (default name `math_learning`).
- A web server whose document root is `public/` (Apache/XAMPP virtual host, nginx + PHP-FPM, or `php -S` for testing).
- Node 18+ only to run the JavaScript tests.

## Install, configure, verify and roll back

```bash
git clone https://github.com/vviktooor/mathLearningSite.git
cd mathLearningSite
mysql -e "CREATE DATABASE math_learning CHARACTER SET utf8mb4"
mysql math_learning < db/schema.sql
mysql -e "CREATE USER 'math'@'localhost' IDENTIFIED BY '<password>'; GRANT INSERT ON math_learning.results TO 'math'@'localhost'"
DB_USER=math DB_PASSWORD=<password> php -S localhost:8080 -t public
```

Configuration: environment variables `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (names in `.env.example`; set them in the virtual host or PHP-FPM pool, never commit values). The app only needs `INSERT` on `results`.

Verify: open the page, finish a 10-question **Test**, save the result and check `SELECT * FROM results ORDER BY id DESC LIMIT 1`.
Roll back: deploy the previous tag or commit; `db/schema.sql` uses `CREATE TABLE IF NOT EXISTS`, so stored results are kept.

## Service health and diagnostics

- The page works but saving shows *The result could not be saved*: check the database variables and grants; the cause is written to the PHP error log with the `save.php:` prefix.
- Blank page: run `php -l public/*.php` and check the PHP error log.
- Health check: `curl -I http://<host>/index.php` returns `200`.

---

This document is updated with each release.
