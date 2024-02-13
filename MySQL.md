# Podizanje MySQL Community Server-a

Na stranicama https://ubuntu.com/
* Enterprise -> Data centre -> Ubuntu Server docs -> Reference -> Databases -> MySQL (Instalation & Configuration)

MySQL je sustav za upravljanje bazom podataka otvorenog koda, koji se obično instalira kao dio popularnog skupa LAMP (Linux, Apache, MySQL, PHP/Python/Perl). Implementira relacijski model i koristi Structured Query Language (poznatiji kao SQL) za upravljanje svojim podacima.

Razmotrit ćemo kako instalirati MySQL verziju 8.0 na Ubuntu 22.04 poslužitelj. Dovršavajući ga, imat ćete radnu relacijsku bazu podataka koju možete koristiti za izradu svoje sljedeće web stranice ili aplikacije.

## Korak 1 — Instaliranje MySQL-a

Na Ubuntu 22.04 možete instalirati MySQL pomoću repozitorija APT paketa. U vrijeme pisanja ovog teksta, verzija MySQL-a dostupna u zadanom repozitoriju Ubuntu je verzija 8.0.35.

Da biste ga instalirali, ažurirajte pakete na svom poslužitelju ako to niste nedavno učinili:
>**`sudo apt update`**

>**`sudo apt list --upgradable # get a list of upgrades`**

>**`sudo apt upgrade`**

Upotrijebite naredbu apt-cache ili naredbu apt kako slijedi za traženje MySQL poslužitelja i klijentskih paketa na vašem Ubuntu 22.04 LTS. Na primjer:
>**`apt-cache search mysql-server`**

Sustav će vratiti popis dostupnih opcija, uključujući Oracle MySQL 8.xx i MariaDB 10.x poslužitelj i klijent na Ubuntu 22.04 LTS:
>**`mysql-server - MySQL database server (metapackage depending on the latest version)`**

>**`mysql-server-8.0 - MySQL database server binaries and system database setup`**

>**`mysql-server-core-8.0 - MySQL database server binaries`**

>**`default-mysql-server - MySQL database server binaries and system database setup (metapackage)`**

>**`default-mysql-server-core - MySQL database server binaries (metapackage)`**

>**`mariadb-server-10.6 - MariaDB database server binaries`**

>**`mariadb-server-core-10.6 - MariaDB database core server files`**

Želite li saznati više o paketu MySQL poslužitelja pod nazivom 'mysql-server-8.0'? Isprobajte apt naredbu kako slijedi na vašem Ubuntu 22.04 LTS računalu prije nego što instalirate mysql na Ubuntu 22.04:
>**`apt info -a mysql-server-8.0`**

### mysql-server-8.0 nasuprot paketu mysql-server-core-8.0:

1. mysql-server-8.0 – U gotovo svim slučajevima potreban vam je ovaj paket. Sadrži binarne datoteke MySQL poslužitelja baze podataka, klijente i postavku baze podataka sustava.
1. mysql-server-core-8.0 – Ovaj paket uključuje binarne datoteke poslužitelja, ali ne sadrži svu infrastrukturu potrebnu za postavljanje baza podataka sustava. Dakle, ovaj je korisniji za one koji postavljaju Linux spremnike (Docker, LXD i drugi) i ne trebaju sve stvari poput mysql klijenata.

Zatim instalirajte paket mysql-server:
>**`sudo apt install mysql-server`**

Provjerite nakon istalacije da li je pokrenut MySQL server!

Ove naredbe će instalirati i pokrenuti MySQL, ali neće od vas tražiti da postavite lozinku ili napravite bilo kakve druge promjene konfiguracije. Budući da ovo ostavlja vašu instalaciju MySQL nesigurnom, ovo ćemo riješiti sljedeće.

## Korak 2 – Konfiguracija MySQL servera
Za nove instalacije MySQL-a, trebali biste pokrenuti uključenu sigurnosnu skriptu sustava za upravljanje bazom podataka. Ova skripta mijenja neke manje sigurne zadane opcije za stvari kao što su onemogućavanje udaljenih prijava root korisnika i uklanjanje oglednih (već predefiniranih od sustava) korisnika.



### Upozorenje:
od srpnja 2022. pojavit će se pogreška kada pokrenete skriptu mysql_secure_installation bez daljnje konfiguracije. Razlog je taj što će ova skripta pokušati postaviti lozinku za korijenski MySQL račun instalacije, ali prema zadanim postavkama na Ubuntu instalacijama ovaj račun nije konfiguriran za povezivanje pomoću lozinke.

Prije srpnja 2022. ova bi skripta tiho otkazivala nakon pokušaja postavljanja lozinke root računa i nastavljanja s ostalim upitima. Međutim, od ovog pisanja skripta će vratiti sljedeću pogrešku nakon što unesete i potvrdite lozinku:

> `Output... `

> `Failed! Error: SET PASSWORD has no significance for user 'root'@'localhost' as the authentication method used doesn't store authentication data in the MySQL server. Please consider using ALTER USER instead if you want to change authentication parameters.`

> `New password:`

Budući da skripta mysql_secure_installation izvodi niz drugih radnji koje su korisne za očuvanje sigurnosti vaše MySQL instalacije, preporučuje se da je pokrenete prije nego što počnete koristiti MySQL za upravljanje svojim podacima. Da biste izbjegli ulazak u ovu rekurzivnu petlju, prvo ćete morati prilagoditi način autentifikacije vašeg root MySQL korisnika.
Otvorite MySQL promp:

> **`$ sudo mysql`**

Zatim pokrenite sljedeću naredbu ALTER USER da promijenite metodu provjere autentičnosti root korisnika u onu koja koristi lozinku. Sljedeći primjer mijenja metodu provjere autentičnosti u mysql_native_password:

> `mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';`

Nakon što napravite ovu promjenu, izađite iz MySQL upita:

> `mysql> exit`

Nakon toga možete pokrenuti skriptu mysql_secure_installation bez problema.

Pokrenite sigurnosnu skriptu sa sudo:
> `sudo mysql_secure_installation`





### Prikaz svih baza na serveru
>**`SHOW DATABASES;`**
