># 1. Stvaranje i pokretanje prve skripte ljuske basha

### *Napravite prvi korak prema skriptiranju ljuske. Saznajte što je potrebno za stvaranje jednostavne skripte za zabavu i kako je pokrenuti.*

### Ako to morate učiniti više puta, automatizirajte ga! 

Često ćete se uvijek iznova ponavljati jedan zadatak na Linuxu. To može biti jednostavna sigurnosna kopija direktorija ili čišćenje privremenih datoteka ili čak kloniranje baze podataka.

Automatizacija zadatka jedan je od mnogih korisnih scenarija u kojima možete iskoristiti moć bash skriptiranja.

Dopustite mi da vam pokažem kako stvoriti jednostavnu skriptu bash ljuske, kako pokrenuti bash skriptu i koje su stvari koje morate znati o skriptiranju ljuske.

## 1.1. Stvaranje i pokretanje prve skripte ljuske
Prvo stvorimo novi direktorij pod nazivom skripte koji će ugostiti sve naše bash skripte.
```
mkdir scripts
cd scripts
```
Sada unutar ovog 'direktorija skripti' stvorite novu datoteku pod nazivom hello.sh pomoću naredbe cat:
```
cat > hello.sh
```
U njega umetnite sljedeći redak tako da ga upišete u terminal:
```
echo 'Hello, World!'
```
Pritisnite Ctrl + D da biste tekst spremili u datoteku i izašli iz naredbe cat.

Također možete koristiti uređivač teksta temeljen na terminalu kao što su Vim, Emacs ili Nano. Ako koristite Linux za stolna računala, možete koristiti i grafički uređivač teksta kao što je Gedit za dodavanje teksta u ovu datoteku.

Dakle, u osnovi koristite naredbu echo za ispis "Hello World". Ovu naredbu možete koristiti izravno na terminalu, ali u ovom testu ovu ćete naredbu pokrenuti kroz skriptu ljuske.

Sada učinite datoteku hello.sh izvršnom pomoću naredbe chmod na sljedeći način:
```
chmod u+x hello.sh
```
I na kraju, pokrenite svoju prvu skriptu ljuske prije hello.sh sa željenim "bashom" ljuske:
```
bash hello.sh
```
Vidjet ćete Hello, World! ispisano na zaslonu. To je vjerojatno bio najlakši hello world program koji ste ikada napisali, zar ne?
Evo snimke zaslona svih gore navedenih koraka:

Slika zaslona:<br>
<img width="675" height="371" alt="s1_1" src="https://github.com/user-attachments/assets/e15111ea-e78f-4a22-9a2b-056ef19efd92" />



Napomena!  
**<ins>Vlasnik treba biti u mogućnosti izvršavati skriptu, ostali ako je potrebno.</ins>**

## 1.2. Pretvaranje Shell skriptu u Bash skriptu
Zbunjeni ste? Nemojte se još više zbuniti. Objasnit ću vam neke stvari.

Bash, koji je skraćeno od "Bourne-Again shell", samo je jedna vrsta mnogih dostupnih shell-ova u Linuxu.

Ljuska je tumač naredbenog retka koji prihvaća i pokreće naredbe. Ako ste ikada prije pokrenuli bilo koju Linux naredbu, tada ste koristili ljusku. Kada otvorite terminal u Linuxu, već pokrećete zadanu ljusku svog sustava.

Bash je često zadana ljuska u većini Linux distribucija. Zbog toga je bash često sinonim za ljusku.

Skripte ljuske često imaju gotovo iste sintakse, ali se ponekad i razlikuju. Na primjer, indeks polja počinje od 1 u Zsh umjesto 0 u bashu. Skripta napisana za Zsh shell neće raditi isto u bashu ako ima nizove.

Da biste izbjegli neugodna iznenađenja, trebali biste reći tumaču da je vaša skripta ljuske napisana za bash shell. Kako se to radi? Ti koristiš shebang!

## 1.3. SheBang linija na početku skripte ljuske
Redak "#!/bin/bash" naziva se shebang linija, a u nekoj literaturi naziva se hashbang linija i to zato što počinje s dva znaka hash '#' i bang '!'.
```
#! /bin/bash
echo 'Hello, World!'
```
Kada uključite redak "#!/bin/bash" na sam vrh skripte, sustav zna da želite koristiti bash kao tumača za svoju skriptu. Dakle, hello.sh skriptu možete pokrenuti izravno sada, a da joj ne prethodite bashu.
<img width="509" height="176" alt="s1_2" src="https://github.com/user-attachments/assets/ef9849a5-0fa3-49e9-a2ab-a65282a629d9" />

