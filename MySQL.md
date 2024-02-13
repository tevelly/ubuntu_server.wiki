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
> **`sudo mysql_secure_installation`**

Ovo će vas provesti kroz niz upita u kojima možete napraviti neke promjene u sigurnosnim opcijama vaše MySQL instalacije. Prvi upit će vas pitati želite li postaviti Validate Password Plugin, koji se može koristiti za testiranje snage lozinki novih MySQL korisnika prije nego što se procijene valjanom.

Ako odlučite postaviti Validate Password Plugin, svaki MySQL korisnik kojeg stvorite i koji se autentificira lozinkom morat će imati lozinku koja zadovoljava pravila koja odaberete:

> `Output`

> `Securing the MySQL server deployment.`

> `Connecting to MySQL using a blank password.`

> `VALIDATE PASSWORD COMPONENT can be used to test passwords`

> `and improve security. It checks the strength of password`

> `and allows the users to set only those passwords which are`

> `secure enough. Would you like to setup VALIDATE PASSWORD component?`

> `Press y|Y for Yes, any other key for No: Y`

> `There are three levels of password validation policy:`

> `LOW    Length >= 8`

> `MEDIUM Length >= 8, numeric, mixed case, and special characters`

> `STRONG Length >= 8, numeric, mixed case, special characters and dictionary file`

> `Please enter 0 = LOW, 1 = MEDIUM and 2 = STRONG:`

>  `2`

Bez obzira odlučite li postaviti Validate Password Plugin, sljedeći upit bit će postavljanje lozinke za MySQL root korisnika. Unesite i potvrdite sigurnu lozinku po svom izboru:

> `Output`

> `Please set the password for root here.`


> `New password:`

> `Re-enter new password:`


Imajte na umu da iako ste postavili lozinku za root MySQL korisnika, ovaj korisnik trenutno nije konfiguriran za autentifikaciju lozinkom prilikom povezivanja na MySQL ljusku.

Ako ste koristili Validate Password Plugin, primit ćete povratne informacije o snazi ​​vaše nove lozinke. Tada će skripta pitati želite li nastaviti s lozinkom koju ste upravo unijeli ili želite unijeti novu. Pod pretpostavkom da ste zadovoljni snagom zaporke koju ste upravo unijeli, unesite Y za nastavak skripte:
> `Output`
> `Estimated strength of the password: 100`
> `Do you wish to continue with the password provided?(Press y|Y for Yes, any other key for No) : Y`

Odatle možete pritisnuti Y, a zatim ENTER kako biste prihvatili zadane postavke za sva sljedeća pitanja. Ovo će ukloniti neke anonimne korisnike i testnu bazu podataka, onemogućiti udaljene root prijave i učitati ova nova pravila tako da MySQL odmah poštuje promjene koje ste napravili.

### Napomena: 
Kada se sigurnosna skripta završi, možete ponovno otvoriti MySQL i promijeniti metodu provjere autentičnosti root korisnika natrag na zadanu, auth_socket. Za autentifikaciju kao root MySQL korisnik pomoću lozinke, pokrenite ovu naredbu:
> `mysql -u root -p`

Zatim se vratite na korištenje zadane metode provjere autentičnosti pomoću ove naredbe:
> `mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH auth_socket;`

To će značiti da se ponovno možete spojiti na MySQL kao vaš root korisnik pomoću naredbe sudo mysql.

Kada skripta završi, vaša instalacija MySQL-a bit će osigurana. Sada možete prijeći na stvaranje namjenskog korisnika baze podataka s MySQL klijentom.

## Korak 3 – Stvaranje namjenskog MySQL korisnika i dodjela prava
Nakon instalacije, MySQL stvara root korisnički račun koji možete koristiti za upravljanje bazom podataka. Ovaj korisnik ima sve privilegije nad MySQL poslužiteljem, što znači da ima potpunu kontrolu nad svakom bazom podataka, tablicom, korisnikom i tako dalje. Zbog toga je najbolje izbjegavati korištenje ovog računa izvan administrativnih funkcija. Ovaj korak opisuje kako koristiti root MySQL korisnika za stvaranje novog korisničkog računa i dodjeljivanje privilegija.

U Ubuntu sustavima koji pokreću MySQL 5.7 (i novije verzije), root MySQL korisnik je postavljen za autentifikaciju pomoću dodatka auth_socket prema zadanim postavkama umjesto pomoću lozinke. Ovaj dodatak zahtijeva da ime korisnika operacijskog sustava koji poziva MySQL klijent odgovara imenu MySQL korisnika navedenog u naredbi, tako da morate pozvati mysql sa sudo privilegijama da biste dobili pristup root MySQL korisniku:
> **`$ sudo mysql`**

### Napomena: 
Ako ste instalirali MySQL drugim načinom i omogućili autentifikaciju lozinkom za root, morat ćete koristiti drugu naredbu za pristup MySQL ljusci. Sljedeće će pokrenuti vaš MySQL klijent s uobičajenim korisničkim povlasticama, a administratorske povlastice unutar baze podataka dobit ćete samo autentifikacijom:
> **`$ mysql -u root -p`**

Nakon što dobijete pristup MySQL promptu, možete stvoriti novog korisnika s naredbom CREATE USER. 

Oni slijede ovu opću sintaksu:
> `mysql> CREATE USER 'username'@'host' IDENTIFIED WITH authentication_plugin BY 'password';`

Nakon CREATE USER navedite korisničko ime. Nakon toga odmah slijedi znak @, a zatim naziv hosta s kojeg će se ovaj korisnik spojiti. Ako ovom korisniku planirate pristupiti samo lokalno s vašeg Ubuntu poslužitelja, možete navesti localhost. Stavljanje korisničkog imena i hosta u jednostruke navodnike nije uvijek potrebno, ali to može pomoći u sprječavanju pogrešaka.

Imate nekoliko opcija kada je riječ o odabiru dodatka za autentifikaciju vašeg korisnika. Prethodno spomenuti dodatak auth_socket može biti prikladan jer pruža snažnu sigurnost bez potrebe da valjani korisnici unesu lozinku za pristup bazi podataka. Ali također sprječava udaljene veze, što može zakomplicirati stvari kada vanjski programi trebaju komunicirati s MySQL-om.

Kao alternativu, možete u potpunosti izostaviti dio sintakse WITH authentication_plugin kako bi se korisnik autentificirao pomoću MySQL-ovog zadanog dodatka, caching_sha2_password. MySQL dokumentacija preporučuje ovaj dodatak za korisnike koji se žele prijaviti s lozinkom zbog njegovih jakih sigurnosnih značajki.

Run the following command to create a user that authenticates with caching_sha2_password. Be sure to change to your preferred username and to a strong password of your choosing:

