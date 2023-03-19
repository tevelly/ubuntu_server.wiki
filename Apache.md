# Podizanje Apache web servera i omogućavanje korisničkih web stranica

1. Na stranicama:
https://ubuntu.com/tutorials/install-and-configure-apache#3-creating-your-own-website
proučiti kako se podiže Apache Web server

2. Po završetku potrebno je pokrenuti sljedeću naredbu:
a2enmod userdir

3. Zatim restartati Apache web server

* Naredba kako provjeriti status Apache servera:
systemctl status apache2

* Pokretanje Apache servera, ukoliko je neaktivan:
systemctl start apache2

* Zaustavljanje Apache servera, ukoliko je aktivan:
systemctl stop apache2

* Restart Apache servera, ukoliko je potrebno:
systemctl restart apache2

## Što je Apache web server?
### Apache je najčešće korišteni web poslužitelj na Linux sustavima.
Web-poslužitelji koriste se za posluživanje web-stranica koje traže klijentska računala.
Klijenti obično traže i pregledavaju web-stranice pomoću aplikacija web-preglednika kao što su Firefox, Opera, Chromium ili Internet Explorer.
Korisnici unose jedinstveni lokator resursa (URL) kako bi pokazali na web-poslužitelj pomoću potpuno kvalificiranog naziva domene (FQDN) i puta do potrebnog resursa.
Na primjer, za prikaz početne stranice web-mjesta Ubuntu korisnik će unijeti samo FQDN:
www.ubuntu.com

Najčešći protokol koji se koristi za prijenos web-stranica je protokol za prijenos hiper teksta (HTTP).
Podržani su i protokoli kao što su Hyper Text Transfer Protocol over Secure Sockets Layer (HTTPS) i File Transfer Protocol (FTP), protokol za prijenos i preuzimanje datoteka.
Apache Web Poslužitelji često se koriste u kombinaciji s modulom baze podataka MySQL, jezikom skriptiranja HyperText Preprocessor (PHP) i drugim popularnim jezicima skriptiranja kao što su Python i Perl.
Ova konfiguracija nazvana je LAMP (Linux, Apache, MySQL i Perl/Python/PHP) i čini moćnu i robusnu platformu za razvoj i implementaciju web aplikacija.