<p><a href="../deployment.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Wdrożenie: mathLearningSite

Autor: WR · [Powrót do README](../../README.pl.md)

## Wymagania i zależności

- PHP 8.1 lub nowszy z `pdo_mysql`.
- MariaDB lub MySQL z jedną bazą (domyślna nazwa `math_learning`).
- Serwer WWW z katalogiem głównym `public/` (wirtualny host Apache/XAMPP, nginx + PHP-FPM albo `php -S` do testów).
- Node 18+ tylko do testów JavaScript.

## Instalacja, konfiguracja, weryfikacja i rollback

```bash
git clone https://github.com/vviktooor/mathLearningSite.git
cd mathLearningSite
mysql -e "CREATE DATABASE math_learning CHARACTER SET utf8mb4"
mysql math_learning < db/schema.sql
mysql -e "CREATE USER 'math'@'localhost' IDENTIFIED BY '<hasło>'; GRANT INSERT ON math_learning.results TO 'math'@'localhost'"
DB_USER=math DB_PASSWORD=<hasło> php -S localhost:8080 -t public
```

Konfiguracja: zmienne środowiskowe `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (nazwy w `.env.example`; ustaw je w wirtualnym hoście lub puli PHP-FPM, nigdy nie commituj wartości). Aplikacja potrzebuje tylko `INSERT` na `results`.

Weryfikacja: otwórz stronę, przejdź 10 pytań w trybie **Sprawdzian**, zapisz wynik i sprawdź `SELECT * FROM results ORDER BY id DESC LIMIT 1`.
Rollback: wdroż poprzedni tag lub commit; `db/schema.sql` używa `CREATE TABLE IF NOT EXISTS`, więc zapisane wyniki zostają.

## Zdrowie usług i diagnostyka

- Strona działa, ale zapis kończy się komunikatem *Nie udało się zapisać wyniku*: sprawdź zmienne bazy i uprawnienia; przyczyna trafia do logu błędów PHP z prefiksem `save.php:`.
- Pusta strona: uruchom `php -l public/*.php` i sprawdź log błędów PHP.
- Kontrola działania: `curl -I http://<host>/index.php` zwraca `200`.

---

Dokument jest aktualizowany przy każdym wydaniu.
