# Podizanje PHP-a i omogućavanje korisničkih web stranica
<p>PHP je jezik skriptiranja opće namjene prikladan za web razvoj. PHP skripte mogu se ugraditi u HTML. Ovaj odjeljak objašnjava kako instalirati i konfigurirati PHP u Ubuntu sustavu s Apache2 i MySQL.</p>
<p>U ovom se odjeljku pretpostavlja da ste instalirali i konfigurirali Apache2 Web Server i MySQL Database Server. Možete se pozvati na odjeljke Apache i MySQL u ovom dokumentu da biste instalirali i konfigurirali Apache2 odnosno MySQL.</p>

## Instalacija
PHP je dostupan u Ubuntu Linuxu. Za razliku od Pythona, koji je instaliran u osnovnom sustavu, PHP se mora dodati.   
Da biste instalirali PHP i Apache PHP modul, u redak terminala možete unijeti sljedeću naredbu:  
`apt install php libapache2-mod-php`  
PHP skripte možete pokrenuti na preko terminala.  Da biste pokrenuli PHP skripte na terminalu, trebali biste instalirati php-cli paket. Da biste instalirali php-cli, možete unijeti sljedeću naredbu: