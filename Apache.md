# Podizanje Apache web servera i omogućavanje korisničkih web stranica

1. Na stranicama:
https://ubuntu.com/tutorials/install-and-configure-apache#3-creating-your-own-website
proučiti kako se podiže Apache Web server

2. Po završetku potrebno je pokrenuti sljedeću naredbu:
a2enmod userdir 
Zatim restartati Apache web server

3. Kreirati testnog korisnika i u njegovom home dir napraviti public_html dir 

* Naredba kako provjeriti status Apache servera:
systemctl status apache2

* Pokretanje Apache servera, ukoliko je neaktivan:
systemctl start apache2

* Zaustavljanje Apache servera, ukoliko je aktivan:
systemctl stop apache2

* Restart Apache servera, ukoliko je potrebno:
systemctl restart apache2