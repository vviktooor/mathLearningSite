<p><a href="../technical-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja techniczna: mathLearningSite

Autor: WR · [Powrót do README](../../README.pl.md)

## Architektura i zależności

| Ścieżka | Rola |
|---|---|
| `public/index.php` | Jedyna strona: język, działanie i tryb z parametrów adresu |
| `public/save.php` | Waliduje i zapisuje zakończony sprawdzian, przekierowuje z powrotem (303) |
| `public/bootstrap.php` | `lang()`, biała lista `pick()`, escapowanie `e()`, połączenie PDO `db()` |
| `public/assets/quiz.js` | Generowanie i sprawdzanie pytań (bez frameworka) |
| `lang/en.php`, `lang/pl.php` | Teksty interfejsu |
| `db/schema.sql` | Tabela `results` |

Bez zewnętrznych bibliotek: PHP z PDO, czysty JavaScript i CSS.

## API, baza danych, integracje, bezpieczeństwo

- Baza: tabela `results` (`first_name`, `last_name`, `class` do 60 znaków, `points` 0–10, `operation` `add|sub|mul|div`, `created_at`).
- `save.php` przyjmuje tylko `POST`, waliduje każde pole i zapisuje zapytaniem przygotowanym (bez SQL injection); błędy trafiają do logu PHP, nie na stronę.
- Wyjście jest escapowane `htmlspecialchars`; `lang`, `op` i `mode` są sprawdzane z białą listą.
- Dane osobowe: zapisywane są imiona, nazwiska i klasy uczniów; trzymaj bazę prywatnie i usuwaj stare wyniki, gdy nie są potrzebne.

## Testy, utrzymanie i diagnostyka

```bash
npm test                      # quiz.js: działania, dzielenie całkowite, brak liczb ujemnych
php tests/lang_test.php       # en.php i pl.php mają te same klucze
for f in public/*.php lang/*.php; do php -l "$f"; done
python3 .github/wr/repo_check.py .
```

Nowy tekst interfejsu: dodaj klucz do `lang/en.php` i `lang/pl.php`, inaczej `lang_test.php` nie przejdzie.

---

Dokument jest aktualizowany przy każdym wydaniu.
