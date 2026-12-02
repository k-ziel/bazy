# Użytkownicy, uprawnienia, widoki i role w MySQL

## Użytkownicy

Konto w MySQL to para `nazwa@host`. `'jan'@'localhost'` i `'jan'@'%'` to dwa różne konta.

```sql
CREATE USER 'jan'@'localhost' IDENTIFIED BY 'Haslo123!';
ALTER USER 'jan'@'localhost' IDENTIFIED BY 'Nowe456!';
ALTER USER 'jan'@'localhost' ACCOUNT LOCK;   -- UNLOCK odblokowuje
DROP USER 'jan'@'localhost';
```

Nowy użytkownik ma tylko `USAGE`, czyli może się zalogować, ale nic więcej.

## Uprawnienia

`GRANT` nadaje, `REVOKE` odbiera, `SHOW GRANTS FOR` wyświetla. Uprawnienia można nadawać na kilku poziomach:

```sql
GRANT SELECT ON \*.\* TO 'jan'@'localhost';                      -- cały serwer
GRANT SELECT, INSERT ON biblioteka.\* TO 'jan'@'localhost';     -- cała baza
GRANT DELETE ON biblioteka.wypozyczenia TO 'jan'@'localhost';  -- tabela
GRANT SELECT (tytul, autor) ON biblioteka.ksiazki TO 'jan'@'localhost'; -- kolumny

REVOKE INSERT ON biblioteka.\* FROM 'jan'@'localhost';
SHOW GRANTS FOR 'jan'@'localhost';
```

* `ALL PRIVILEGES` to wszystkie prawa na danym poziomie, poza `GRANT OPTION`.
* `WITH GRANT OPTION` na końcu `GRANT` pozwala użytkownikowi nadawać swoje prawa dalej.
* `REVOKE` musi mieć ten sam poziom co `GRANT`. Nie odbierzesz prawa do tabeli poleceniem na całą bazę.
* Uprawnienia są sumowane. Jeśli ktoś ma `SELECT` na całą tabelę, to `SELECT` na kolumny niczego nie ogranicza. Trzeba najpierw odebrać prawo do tabeli.
* `REVOKE` nie usuwa konta, robi to tylko `DROP USER`.

## Widoki

Widok to zapisane zapytanie `SELECT`, które zachowuje się jak tabela wirtualna i nie przechowuje własnych danych. Służy do ukrywania kolumn lub wierszy i upraszczania zapytań.

```sql
CREATE VIEW v\_dostepne AS
SELECT id, tytul, autor FROM ksiazki WHERE dostepna = 1;

CREATE OR REPLACE VIEW v\_dostepne AS
SELECT id, tytul, autor, rok FROM ksiazki WHERE dostepna = 1;

SHOW CREATE VIEW v\_dostepne;
DROP VIEW v\_dostepne;
```

* `CREATE OR REPLACE` zmienia definicję, a jeśli widoku nie ma, tworzy go.
* Do tworzenia widoku potrzeba `CREATE VIEW`, do usuwania `DROP`, a do `SHOW CREATE VIEW` prawa `SHOW VIEW`.
* Użytkownik z `SELECT` tylko na widok nie widzi tabeli źródłowej:

```sql
GRANT SELECT ON biblioteka.v\_dostepne TO 'jan'@'localhost';
```

## Role

Rola to nazwany zestaw uprawnień, który przypisujesz wielu użytkownikom naraz. Dzięki temu zmiana w roli działa od razu u wszystkich.

```sql
CREATE ROLE 'czytelnik';
GRANT SELECT ON biblioteka.ksiazki TO 'czytelnik';
GRANT SELECT ON biblioteka.v\_dostepne TO 'czytelnik';

GRANT 'czytelnik' TO 'jan'@'localhost';
SET DEFAULT ROLE 'czytelnik' TO 'jan'@'localhost';
```

* Samo `GRANT rola TO użytkownik` nie wystarczy. Rola musi być aktywna, więc ustawiasz ją jako domyślną albo użytkownik wpisuje `SET ROLE 'czytelnik';`.
* `SHOW GRANTS FOR 'jan'@'localhost' USING 'czytelnik';` pokazuje też uprawnienia wynikające z roli.
* `REVOKE` na roli działa jak na użytkowniku.
* `DROP ROLE 'czytelnik';` usuwa rolę, a użytkownicy tracą prawa z niej wynikające. Prawa nadane im bezpośrednio zostają.

