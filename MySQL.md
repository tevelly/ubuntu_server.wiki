# Podizanje MySQL Community Server-a

Na stranicama https://ubuntu.com/
* Enterprise -> Data centre -> Ubuntu Server docs -> Reference -> Databases -> MySQL (Instalation & Configuration)


### Pregled korisnika MySQL-a
>**`SELECT User, Host, authentication_string FROM mysql.user;`**
*   SELECT govori MySQL-u da tražite podatke.
*   User, Host, authentication_string govori MySQL-u koja polja želite pregledati. U ovom slučaju, trebamo username, host asociran s username-om, i kriptiranu lozinku.
*    FROM mysql.user " govori MySQL-u da dohvati podatke iz MySQL baze i user tablice
*    Točka zarez (;) završavamo naredbu.

### Kreiranje baze podataka
>**`CREATE DATABASE mojaNovaBazaProizvoljnogImena;`**

### Prikaz svih baza na serveru
>**`SHOW DATABASES;`**
