Najprv je potrebné si nainštalovať databázu bez nej vám appka nebude fungovať.

Čiže najprv je potrebné stiahnuť si a nainštalovať PostgreSQL 9.5.

Tieto linky a príkazy sa vám budú hodiť ak používate Ubuntu:

`
https://tecadmin.net/install-postgresql-server-on-ubuntu/

install:
sudo apt-get install postgresql pgadmin3  --inštalácia pgAdmin 3 (zrejme nebude treba)

https://stackoverflow.com/questions/9539001/login-to-postgresql-login-failed
`

Pri inštalácii je potrebné aby ste vytvorili užívateľa postgres s heslom test. Bude to využívané v appke a bez toho to nebude fungovať.
Ďalej je potrebné aby ste sa naňho pripojili a vytvorili tam databázu langusta3. 

`
Návod cez IDE datagrip:

Zvoliť + -> Data Source -> PostgresSQL. Vyskočí na vás dialógové okno. Tam zadať Host: localhost, Port: 5432, Database: postgres, User: postgres, Password: test, url: jdbc:postgresql://localhost:5432/postgres. V datagripe by sa malo vytvoriť niečo ako postgres@langusta3. Kliknúť na to pravým a new -> database, name: langusta3.

Potom zasa. Zvoliť + -> Data Source -> PostgresSQL. Vyskočí na vás dialógové okno. Tam zadať Host: localhost, Port: 5432, Database: langusta3, User: postgres, Password: test, url: jdbc:postgresql://localhost:5432/langusta3.
`