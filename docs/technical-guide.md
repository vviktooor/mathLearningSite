<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/technical-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Technical guide: mathLearningSite

Author: WR · [Back to README](../README.md)

## Architecture and dependencies

| Path | Role |
|---|---|
| `public/index.php` | The only page: language, operation and mode from the query string |
| `public/save.php` | Validates and stores a finished test, redirects back (303) |
| `public/bootstrap.php` | `lang()`, `pick()` whitelist, `e()` escaping, `db()` PDO connection |
| `public/assets/quiz.js` | Question generation and checking (no framework) |
| `lang/en.php`, `lang/pl.php` | Interface strings |
| `db/schema.sql` | `results` table |

No external libraries: PHP with PDO, plain JavaScript and CSS.

## API, database, integrations, security

- Database: table `results` (`first_name`, `last_name`, `class` up to 60 characters, `points` 0–10, `operation` `add|sub|mul|div`, `created_at`).
- `save.php` accepts only `POST`, validates every field and inserts with a prepared statement (no SQL injection); errors go to the PHP log, not to the page.
- Output is escaped with `htmlspecialchars`; `lang`, `op` and `mode` are checked against whitelists.
- Personal data: pupils' names and classes are stored; keep the database private and delete old results when no longer needed.

## Tests, maintenance and diagnostics

```bash
npm test                      # quiz.js: operations, whole-number division, no negatives
php tests/lang_test.php       # en.php and pl.php have the same keys
for f in public/*.php lang/*.php; do php -l "$f"; done
python3 .github/wr/repo_check.py .
```

New interface text: add the key to both `lang/en.php` and `lang/pl.php`, otherwise `lang_test.php` fails.

---

This document is updated with each release.
