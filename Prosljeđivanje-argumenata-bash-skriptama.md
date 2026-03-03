># 3. Prosljeđivanje argumenata bash skriptama

### *U trećem dijelu Bash skriptiranja naučit ćete proslijediti argumente skripti bash ljuske. Također ćete naučiti o posebnim varijablama bash ljuske.*

### Argumenti mogu biti korisni, posebno s Bashom!

Do sada ste naučili kako koristiti varijable kako bi vaše bash skripte bile dinamične i generičke, tako da reagiraju na različite podatke i različite korisničke unose.

U ovom ćete dijelu naučiti kako možete prenijeti varijable na bash skripte iz naredbenog retka.

Prije nego krenemo raditi skriptu:
- wc naredba nam prebrojava riječi.
- wc -l ispisuje samo broj redaka koji su prisutni u datoteci (i prazni redovi između teksta se broje)
  Znak < u ovom slućaju preusmjerava ulaz. Preusmjeravanje zadajemo operatorom < iza kojeg treba navesti ime datoteke koja se povezuje sa standardnim ulazom. Operator i ime datoteke treba navesti iza naredbe.

## 3.1. Prosljeđivanje argumenta skripti ljuske basha
Sljedeći count_lines.sh skripta ispisat će ukupan broj redaka koji postoje u bilo kojoj datoteci koju korisnik unese:
```
#!/bin/bash

echo -n "Please enter a filename: "
read filename
nlines=$(wc -l < $filename)

echo "There are $nlines lines in $filename"
```
Naredba nlines=$(wc -l < $filename),  prebrojava broj linija iz datoteke koju smo zadali.
Otvorite datoteku godine.sh i prebrojite sve linije što ste napisali.
Ukucajte zatim sljedeću naredbu wc -l godine.sh, i dobit ćete isti broj kao i što ste sami prebrojali linije koda.
Operator < preusmjerit standardni unos, recimo umjesto s tipkovnice podatke će učitati iz neke datoteke. Pri tome naredba ne zna da je došlo do preusmjeravanja.

Na primjer, korisnik može unijeti datoteku /etc/passwd i skripta će kao rezultat ispisati broj redaka:<br>
<img width="519" height="102" alt="s3_1" src="https://github.com/user-attachments/assets/0369f8c3-1fb5-4487-ae54-6cb8a36f712b" />


Ova skripta radi dobro; Međutim, postoji mnogo bolja alternativa!

Umjesto da od korisnika zatražimo naziv datoteke, možemo natjerati korisnika da jednostavno proslijedi naziv datoteke kao argument naredbenog retka dok izvodi skriptu na sljedeći način:

./count_lines.sh /etc/passwd

Prvom argumentu bash (poznatom i kao pozicijski parametar) može se pristupiti unutar vaše bash skripte pomoću varijable od $1.

Tako u count_lines.sh skripti možete zamijeniti varijablu naziva datoteke s 1$ na sljedeći način:
```
#!/bin/bash

nlines=$(wc -l < $1)
echo "There are $nlines lines in $1"
```
Primijetite da su izostavljene i naredbe za čitanje i prvi echo, jer više nisu potrebne!

Konačno, možete pokrenuti skriptu i proslijediti bilo koju datoteku kao argument:
```
./count_lines.sh    /etc/group
There are 73 lines in /etc/group
```

## 3.2. Prosljeđivanje više argumenata skripti ljuske basha

Svojoj bash skripti možete proslijediti više od jednog argumenta. Općenito, ovdje je sintaksa prosljeđivanja više argumenata bilo kojoj bash skripti:
```
script.sh arg1 arg2 arg3  …
```
Na drugi argument referencirat će varijabla od 2$, treći argument se odnosi na 3$,.. itd.

Varijabla od 0$ sadrži naziv vaše bash skripte u slučaju da se pitate!

Sada možemo urediti našu count_lines.sh bash skriptu tako da može brojati retke više datoteka:
```
#!/bin/bash

n1=$(wc -l < $1)
n2=$(wc -l < $2)
n3=$(wc -l < $3)

echo "There are $n1 lines in $1"
echo "There are $n2 lines in $2"
echo "There are $n3 lines in $3"
```
Sada možete pokrenuti skriptu i proslijediti tri datoteke kao argumente bash skripti:<br>
<img width="837" height="101" alt="s3_2" src="https://github.com/user-attachments/assets/03bd7c24-8f28-4fa9-8b42-83468c1b5e8b" />


Kao što možete vidjeti, skripta emitira broj redaka svake od tri datoteke; i nepotrebno je reći da je redoslijed argumenata važan, naravno.

## 3.3. Budite kreativni s argumentima u Bash ljusci

Postoji puno Linux naredbi.

Neki od njih su malo komplicirani jer mogu imati dugu sintaksu ili dugi niz opcija koje možete koristiti.

Srećom, možete koristiti bash argumente kako biste naredbu pretvorili u prilično jednostavan zadatak!

Da biste demonstrirali, pogledajte sljedeću find.sh bash skriptu:
```
#!/bin/bash

find / -iname $1 2> /dev/null
```
To je vrlo jednostavan scenarij koji se još uvijek može pokazati vrlo korisnim! Skripti možete unijeti bilo koji naziv datoteke kao argument i on će prikazati mjesto vaše datoteke:<br>
<img width="510" height="71" alt="s3_3" src="https://github.com/user-attachments/assets/afefba44-db30-47e9-9bda-a768de22c9b7" />


Vidite kako je to sada mnogo lakše nego upisati cijelu naredbu za traženje! Ovo je dokaz da možete koristiti argumente za pretvaranje bilo koje duge komplicirane naredbe u Linuxu u jednostavnu bash skriptu.

Ako se pitate o 2 > /dev/null, to znači da se na zaslonu neće prikazati poruka o pogrešci (poput datoteke). Predlažem da pročitate o preusmjeravanju stderra u Linuxu i /dev/null kako biste stekli više znanja o ovoj temi.

Pojašnjenje stderra:
```
NAREDBA > DATOTEKA
NAREDBA >> DATOTEKA
```
U prvom slučaju, ljuska će otvoriti novu datoteku sa zadanim imenom, a u drugom će slučaju standardni izlaz preusmjeriti na kraj već postojeće datoteke (u datoteku će se nadopisivati). Ako u drugom slučaju navedena datoteka ne postoji, otvorit će se nova datoteka.

## <span style="background-color:#fff; padding:6px; border-left:4px solid #;"> 3.4. Bonus savjet: Posebne varijable u Bash ljusci </span>

Bash ima puno ugrađenih posebnih varijabli koje su prilično korisne i dostupne su vam na raspolaganju.
Tablica u nastavku ističe najčešće posebne ugrađene bash varijable:<br>

| Special Variable | Description |
|------------------| ------------- |
| $0               | The name of the bash script.|
| \$1, \$2...$n    | The bash script arguments.|
| $$               | The process id of the current shell.|
| $#               | The total number of arguments passed to the script.|
| $@               | The value of all the arguments passed to the script.|
| $?               | The exit status of the last executed command.| 
| $!               | The process id of the last executed command.| 

Vidjeti ove posebne varijable na djelu.
Napravite variables.sh bash skriptu.
```
#!/bin/bash

echo "Name of the script: $0"
echo "Total number of arguments: $#"
echo "Values of all the arguments: $@"
```
Sada možete proći sve argumente koje želite i pokrenuti skriptu:<br>
<img width="708" height="119" alt="s3_4" src="https://github.com/user-attachments/assets/fdc0a11c-faba-44a5-9108-49a337bd7657" />