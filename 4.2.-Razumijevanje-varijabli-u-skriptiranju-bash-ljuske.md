># 2. Razumijevanje varijabli u skriptiranju bash ljuske

### *U ovom dijelu saznajte više o korištenju varijabli u skriptama bash ljuske.*

### Vrijeme se mijenja, kao i varijable!

Sigurno ste se dosta "igrali" s varijablama ako ste radili bilo kakav program.

Ako nikada prije niste radili s varijablama, možete ih zamisliti kao spremnik koji pohranjuje dio informacija koji se s vremenom može razlikovati.

Varijable uvijek dobro dođu tijekom pisanja bash skripte, a u ovom ćete naučiti kako koristiti varijable u svojim bash skriptama.

## 2.1. Korištenje varijabli u skriptama bash ljuske

U posljednjem dijelu u ovoj seriji naučili ste napisati hello world program u bashu.
```
#! /bin/bash
echo 'Hello, World!'
```
To je bio jednostavan scenarij Hello Worlda. Učinimo to boljim Hello Worldom.

Poboljšajmo ovu skriptu pomoću varijabli ljuske tako da pozdravlja korisnike s njihovim imenima. Uredite skriptu hello.sh i koristite naredbu za čitanje da biste dobili unos od korisnika:
```
#! /bin/bash
echo "Koje je tvoje ime, korisnice?"
read name
echo "Hello, $name"
```
Sada, ako pokrenete svoj hello.sh skriptu, tražit će od vas vaše ime, a zatim će vas dočekati s bilo kojim imenom koje upišete:
```
korisnik@myserver:~/scripts$ ./hello.sh
echo "Koje je tvoje ime, korisnice?"
Stjepan
Dobar dan, Stjepan
```
U gornjem primjeru napisali smo Stjepan kao svoje ime, a zatim nas je dočekalo s "Dobar dan, Stjepane". To je definitivno puno bolje od generičkog programa "Hello, World". Zar se ne slažete?<br>
<img width="441" height="231" alt="s2_1" src="https://github.com/user-attachments/assets/0675e8f6-19f5-484f-8fe4-d99cf947eee0" />


## 2.2. Korak po korak objašnjenje gornje skripte
Sada idemo preko scenarija red po redak ovdje kako bismo bili sigurni da sve razumijete.

Prvo smo uključili shebang liniju kako bih izričito izjavili da ćemo koristiti bash shell za pokretanje ovog scenarija.
```
#!/bin/bash
```
Zatim molimo korisnika da unese svoje ime:
```
echo "Koje je tvoje ime, korisnice?"
```
To je samo jednostavna naredba za ispis linije do terminala; Prilično samorazumljivo.

Evo linije u kojoj se događa sva magija:
```
read name
```
Ovdje smo koristili naredbu čitanja za prijenosa kontrole s pokrenute skripte na korisnika, tako da korisnik može unijeti ime, a zatim pohraniti bilo kojeg unesenog korisnika, u varijablu 'name'.

Konačno, skripta pozdravlja korisnika unesenim imenom:
```
echo “Hello, $name”
```
Imajte na umu da morate prethoditi nazivu varijable znakom dolara da biste dobili vrijednost pohranjenu u nazivu varijable. Ako izostavite znak dolara, umjesto toga prikazat će se "Hello, name".

Ovaj znak dolara poznat je kao operator dereference u bash skriptiranju.

## 2.3. Cijeli brojevi, nizovi ili znakovi? Kako stvoriti različite vrste podataka u bash ljusci?

"Poigrajmo" se još malo s varijablama.

Znak jednakosti možete koristiti za stvaranje i postavljanje vrijednosti varijable. Na primjer, sljedeći redak stvorit će varijablu pod nazivom dob i postavit će njezinu vrijednost na 27.
```
age=27
```
Nakon što stvorite dobnu varijablu, možete promijeniti njezinu vrijednost koliko god želite.
```
age=3
```
Gornja naredba mijenja vrijednost promjenjive varijable dobi s 27 na 3. Kad bi se samo vremena mogla vratiti …….!
Varijable mogu sadržavati različite vrste podataka; Varijable mogu pohraniti cijele brojeve, nizove i znakove.
```
letter=’c’
color=’blue’
year=2020
```
## 2.4. Konstantne varijable u bash ljusci

Također možete stvoriti konstantnu varijablu, odnosno varijablu čija se vrijednost nikada neće promijeniti! To se može učiniti prethodnim nazivom varijable pomoću naredbe samo za čitanje (readonly):
```
readonly PI=3.14159
```
Gornja naredba stvorit će konstantnu varijablu PI i postaviti njezinu vrijednost od 3,14159. Sada, ne možete promijeniti vrijednost konstantne varijable, ako pokušate, dobit ćete pogrešku:
```
bash: PI: readonly variable
```
Kao što možete vidjeti, možete pročitati samo vrijednost konstantne varijable, ali nikada ne možete promijeniti njezinu vrijednost nakon što je stvorena.<br>
<img width="568" height="208" alt="s2_2" src="https://github.com/user-attachments/assets/e034330c-2589-46fb-a9ba-56a2900b0fb1" />


## 2.5. Zamjene naredbi

Mogućnost pohranjivanja izlaza naredbe u varijablu naziva se zamjena naredbi i to je daleko jedna od najnevjerojatnijih značajki basha.

Naredba datum klasičan je primjer za demonstraciju zamjene naredbi:
```
TODAY=$(date)
```
Gornja naredba pohranit će izlaz datuma naredbe u varijablu TODAY. Primijetite, kako trebate zatvoriti naredbu datuma unutar para zagrada i znaka dolara (s lijeve strane).<br>
<img width="502" height="104" alt="s2_3" src="https://github.com/user-attachments/assets/e3276246-77a3-4b12-ae8c-f06104ef26f2" />


Naredbu možete priložiti i u paru navodnika unatrag:
```
TODAY=`date`
```
Metoda povratnog citata stari je način zamjene naredbi, pa vam toplo preporučujem da je izbjegavate i držite se modernog pristupa:
```
variable=$(command)
```
Prije nego što krenete, pokušajte pretvoriti skriptu Hello World u pametnu HelloWorld skriptu

Budući da ste upravo naučili kako izvršiti zamjenu naredbi, imalo bi smisla posjetiti skriptu Hello World posljednji put kako biste je usavršili!

Posljednji put ste od korisnika zatražili da unese svoje ime kako bi ih skripta pozdravila; Ovaj put nećete pitati, vaš scenarij to već zna!

Koristite naredbu whoami zajedno sa zamjenom naredbi kako biste pozdravili onoga tko pokrene skriptu:
```
#! /bin/bash
echo "Hello, $(whoami)"
```
Kao što vidite, trebale su vam samo dvije linije! Sada pokrenite skriptu:
```
./hello.sh
```
Djeluje kao magija!<br>
<img width="479" height="175" alt="s2_4" src="https://github.com/user-attachments/assets/09c20417-d5db-4aa9-85f1-706d7cbd1701" />
