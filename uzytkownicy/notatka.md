tworzenie użytkownika i roli:

create user <"nazwa">@<"host"> identified by <"haslo">;

create role <"nazwa roli">;



nadawanie i odbieranie ról (żeby rola w ogóle działała po nadaniu, trzeba ją jeszcze aktywować):

grant <"nazwa roli"> to <"nazwa">@<"host">;

revoke <"nazwa roli"> from <"nazwa">@<"host">;

set default role <"nazwa roli"> to <"nazwa">@<"host">;

set role <"nazwa roli">;



odbieranie uprawnień i podgląd uprawnień:

revoke <uprawnienie> \[<lista kolumn>] on <obiekt> from <uzytkownik>;

show grants for <uzytkownik>;



przeładowanie uprawnień (gdy zmieniasz coś ręcznie w tabelach systemowych):

flush privileges;



usuwanie roli /uzytkownika



drop user <"nazwa">@<"host">

drop role <"nazwa roli">



zmiana właściwości konta/roli odbywa się przez zmianę zawartości odpowiednicj table w bazie MySQL np. tablea

user



zmiana hasla z poziomu konta root:

set password for <"nazwa">@<"host"> =< "haslo">



właczyć/wyłaczyć konto:

alter user <"nazwa">@<"host"> account <lock|unlock>



wymuszenie zmiany hasla po zalogowaniu przez uzytkownika:

alter user <"nazwa">@<"host"> password expire ;



Nymuszenie ilosci połaczeń lub ilości zapytań



alter user <"nazwa">@<"host"> WITH

MAX\_QUERIES\_PER\_HOUR <ilosc>

MAX\_UPDATES\_PER\_HOUR <ilosc>

MAX\_CONNECTIONS\_PER\_HOUR <ilosc>

MAX\_USER\_CONNECTIONS <ilosc>



Uprawnienia MySQL określają jakie polecenia może wykonywac użytkownik :



grant <uprawnienie> \[<lista kolumn>] on <obiekt> to <uzytkownik>

uprawnienie - zestaw polecen ktore moze wykonac

lista kolumn - nazwy kolumn w wybranym obiekcie do ktorego bedzie przypisane uprawnienie

obiekt - nazwa bazy lub tabeli do ktorej przypisujemy uprawnienie

\*.\* - wszystkie obiekty w bazie

baza.\* - wszystkie tabele w danej bazie

baza.tabela - tylko do danej tabeli w danej bazie

uzytkownik - podajemy nazwe i hosta (czyli np. krecik@%)



CREATE user 'uczen2'@'%' identified by 'haslo123';

show grants for 'uczen2'@'%';

use ti2\_uczelnia;

show tables;

describe sale;

select \* from sale;



\-----uczen2 może wyswietlać zawartośc i strukturę tabeli

CREATE user 'gosc2'@'%' identified by 'haslo123';

grant select on ti2\_uczelnia.przedmioty to 'gosc2'@'%';



grant select(nazwisko) on ti2\_uczelnia.pracownicy to 'gosc2'@'%';

