# Podizanje PHP-a i omogućavanje korisničkih web stranica
<p>PHP je jezik skriptiranja opće namjene prikladan za web razvoj. PHP skripte mogu se ugraditi u HTML. Ovaj odjeljak objašnjava kako instalirati i konfigurirati PHP u Ubuntu sustavu s Apache2 i MySQL.</p>
<p>U ovom se odjeljku pretpostavlja da ste instalirali i konfigurirali Apache2 Web Server i MySQL Database Server. Možete se pozvati na odjeljke Apache i MySQL u ovom dokumentu da biste instalirali i konfigurirali Apache2 odnosno MySQL.</p>

## Instalacija
PHP je dostupan u Ubuntu Linuxu. Za razliku od Pythona, koji je instaliran u osnovnom sustavu, PHP se mora dodati.   
Da biste instalirali PHP i Apache PHP modul, u redak terminala možete unijeti sljedeću naredbu:  
>**`apt install php libapache2-mod-php`**  

PHP skripte možete pokrenuti na preko terminala.  
Da biste pokrenuli PHP skripte na terminalu, trebali biste instalirati php-cli paket.  
Da biste instalirali php-cli, možete unijeti sljedeću naredbu:  
>**`apt install php-cli`**  

PHP skripte možete izvršiti i bez instaliranja Apache PHP modula.  
Da biste to postigli, trebali biste instalirati php-cgi paket putem ove naredbe:  
>**`apt install php-cgi`**  

Da biste koristili MySQL s PHP-om, trebali biste instalirati php-mysql paket, na sljedeći način:  
>**`apt install php-mysql`**  

Slično tome, za korištenje PostgreSQL-a s PHP-om trebali biste instalirati php-pgsql paket:  
>**`apt install php-pgsql`**  

Ako ste instalirali libapache2-mod-php ili php-cgi pakete, PHP skripte možete pokrenuti iz svog web preglednika.  
Ako ste instalirali php-cli paket, PHP skripte možete pokrenuti putem terminala.  
Prema zadanim postavkama, kada je instaliran libapache2-mod-php, web-poslužitelj Apache 2 konfiguriran je za pokretanje PHP skripti pomoću ovog modula.  
Provjerite postoje li datoteke  
* /etc/apache2/mods-enabled/php8.*.conf i 
* /etc/apache2/mods-enabled/php8.*.load  

Ako ne postoje, modul možete omogućiti pomoću naredbe a2enmod.  
Nakon što instalirate pakete povezane s PHP-om i omogućite Apache PHP modul, trebali biste ponovno pokrenuti Apache2 web-poslužitelj za pokretanje PHP skripti pokretanjem sljedeće naredbe:  
>**`sudo systemctl restart apache2.service`**  

## Testiranje  
Da biste provjerili instalaciju, možete pokrenuti sljedeću PHP php info skriptu:  
`<?php`  
`phpinfo();`  
`?>`  
Sadržaj možete spremiti u datoteku phpinfo.php i smjestiti ga u direktorij DocumentRoot web-poslužitelja Apache2 (/var/www/html/).  
Usmjeravanjem preglednika na `http://hostname/phpinfo.php` prikazat će se vrijednosti različitih PHP konfiguracijskih parametara.  


Materijal preuzet sa stranice:
[https://ubuntu.com/server/docs/programming-php](https://ubuntu.com/server/docs/programming-php)

