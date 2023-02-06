# **HON-ING d.o.o.**


# 1. Opis poduzeća 

Tiskara HON-ING d.o.o. privatno je poduzeće koje se bavi proizvodnjom fleksibilne ambalaže. Poduzeće nudi usluge savjetovanja, grafičke pripreme, izradu uzorka, tisak, te dorade i kontrole kvalitete. Poduzeće se nalazi u Krapinsko-zagorskoj županiji, u mjestu Vrankovec. Proizvodnja se bazira na tehnikama FLEXO tiska I OFFSET tiska. U poduzeću se na najvišoj razini nalaze dva direktora koji su ujedno i vlasnici poduzeća, te se oni odgovorni za planiranja, postavljanje ciljeva i delegiranja. U suradnji s voditeljima odjela, prenose im svoje strategije, te se tako upravlja cijelim poslovanjem. Direktori surađuju sa dobavljačima i kupcima na način da su prisutni tokom sastanaka i dogovora, te prezentacija. Na razini upravljanja nalaze se voditelji odijela koji donose odluke vezane za odvijanje posla unutar njihovog odijela. U slučaju da se dogodi nešto neočekivano unutar njihovog odijela, radnici ih kontaktiraju te rješavaju probleme ili daju upute za rješavanje problema. Kod donošenja važnih odluka koje su povezane sa poslovnim procesima i aktivnostima u poduzeću, direktor se uvijek konzultira sa voditeljima odjela iako oni nemaju pravo odlučivanja. Ispod voditelja u poduzeću se radnici koji su operativna razina poduzeća. Oni od svojih voditelja dobivaju smjernice i prema njima obavljaju posao. Svaki voditelj određuje kojem će radniku zadati koji posao i kada ga radnik bude trebao izvršiti. Poduzeće se dijeli na osam organizacijskih jedinica, a one su: Prodaja, Nabava, Proizvodnja, Skladište, Servis, Kontrola, Računovodstvo i Uprava.


## 1.1 Cilj aplikacije

Cilj aplikacije jest pružiti poduzeću HON-ING d.o.o. internu aplikaciju pomoću koje bi lakše mogli komunicirati međusobno, prenositi informacije te jednostavnije pratili sve aktivnosti vezane uz djelatnosti poduzeća. 


Prema traženom cilju i dogovoru sa poduzećem HON-ING d.o.o., definirani su sljedeći ciljevi: 
 - Pružiti korisnicima poduzeća HON-ING d.o.o. platformu za olakšavanje poslovanja, praćenje događaja i obavještavanje, kako zaposlenicima tako i voditeljima poduzeća.
 - Omogućiti korisnicima ove aplikacije prijavu i korištenje usluga koje su neophodne za obavljanje rada te usluge koje služe olakšavanju praćenja rada zaposlenicima.
 - Omogućiti praćenje godišnjih odmora i slobodnih dana zaposlenika te prijavljivanje istih.
 - Omogućiti praćenje robe na skladištu, odnosno njena unosa/izlaza.
 - Omogućiti voditeljima poduzeća statistički pregled nad poslovanjem cjelokupnog poduzeća, u cilju poboljšavanja poslovanja.
 - Omogućiti unos i praćenje zahtjeva klijenata te usluga koje se nude.
 - Omogućiti ažurno obavještavanje o bitnim događanjima unutar poduzeća.
 - Omogućiti administratorima upravljanje nad ulogama zaposlenika, odnosno zadavanja funkcionalnosti kojima mogu pristupati.
 - Omogućiti voditeljima odjela praćenje odjela, i zaposlenika unutar odjela, za koji su zaduženi.
 - Omogućiti Superadministratoru pregled nad poduzećima te dodavanje istih.


## 1.2. Specifikacija aplikacije
U ovoj aplikaciji integrirane su sljedeće funkcionalnosti:
 - Prijava u sustav
 - Administriranje zaposlenika (unos/izmjena/dodavanje/uloga zaposlenika i sl.)
 - Raspored smjena zaposlenika
 - Pregled i rezervacija godišnjeg odmora i slobodnih dana
 - Statistika za unaprijeđenje poslovanja
 - Vođenje evidencije materijala i gotovih proizvoda
 - Generalne obavijesti i novosti
 - Zaprimanje narudžbe i kreiranje ponude


   
## 1.3. Tehnologije korištene za izradu aplikacije
Glavno integrirano razvojno okruženje u kojoj ćemo razvijati ovu desktop aplikaciju jest Microsoft Visual Studio 2019, Community Eddition na Windows 10 operacijskom sustavu. Za izradu baze podataka koristiti će se SQL Server Management Studio. Verzioniranje koda vršit će se preko GitHub-a, a dokumentaciju preko GitHub Wiki-ja. Za sve potrebne dijagrame i slike koristiti ćemo web aplikaciju Visual Paradigm Community Edition.
 
<br>
<br>

# 2. Obrazac za prijavu
Prilikom pokretanja aplikacije otvara se zaslon za prijavu. Gdje je potrebno unijeti korisničke podatke kako bi se mogli prijaviti u aplikaciju.


[![Zaslon za prijavu](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/1.%20login.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/1.%20login.png)


*Slika 1. Zaslon za prijavu*

<br>


Primijetimo da je gumb „PRIJAVA“ onemogućen sve dok se ne unese ispravna e-mail adresa.


[![Zaslon za prijavu - uneseni podaci](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/2.%20login%20-%20ispunjeno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/2.%20login%20-%20ispunjeno.png)

*Slika 2. Zaslon za prijavu - uneseni podaci*

<br>

Pritiskom na gumb X u gornjem desnom kutu aplikacija se zatvara, a ako želimo vidjeti lozinku koju smo unijeli, potrebno je kliknuti na gumb „Prikaži lozinku“.


[![Zaslon za prijavu - prikazana lozinka](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/3.%20login%20-%20prikazi%20lozinku.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/3.%20login%20-%20prikazi%20lozinku.png)


*Slika 3. Zaslon za prijavu – prikazana lozinka*

<br>


Nakon što se klikne na gumb „PRIJAVA“, započinje učitavanje, odnosno pretraživanje unesenih podataka u bazi podataka.


[![Zaslon za prijavu – učitavanje](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/4.%20login%20-%20ucitavanje.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/4.%20login%20-%20ucitavanje.png)

*Slika 4. Zaslon za prijavu – učitavanje*

<br>

U slučaju da je prijava bila uspješna, ispisuje se poruka o uspješnoj prijavi i otvara početna stranica HONINGION aplikacije. 


[![Zaslon za prijavu – uspješna prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/5.%20Login%20-%20krivi%20podaci.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/5.%20Login%20-%20krivi%20podaci.png)

*Slika 5. Zaslon za prijavu – uspješna prijava*

<br>

U suprotnome se ispisuje poruka o pogrešnim podacima u obliku Windows notifikacije i zahtjeva se ponovni unos podataka.


[![Zaslon za prijavu – neuspješna prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/6.%20Login%20-%20uspje%C5%A1na%20prijava.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/6.%20Login%20-%20uspje%C5%A1na%20prijava.png)

*Slika 6. Neuspješna prijava*

<br>
<br>

# 3. Početni zaslon

U slučaju uspješne prijave otvara se početni zaslon. Ovisno o ulozi, svakom korisniku omogućene su neke funkcionalnosti aplikacije.


[![Zaslon za prijavu – početni zaslon](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/7.%20Home%20-%20pocetno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/7.%20Home%20-%20pocetno.png)

*Slika 7. Zaslon za prijavu – početni zaslon*

<br>

Klikom na gumb „ODJAVA“  otvara se poruka koja traži potvrdu od strane korisnika. Klikom na „Da“ odjavljuje se i ponovo se otvara zaslon za prijavu.


[![Početni zaslon – odjava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/8.%20Home%20-%20odjava.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/8.%20Home%20-%20odjava.png)

*Slika 8. Početni zaslon - Odjava*

<br>

Jedna „skrivena“ mogućnost jest pomoć, odnosno Help prozor. Ona se otvara klikom na gumb F1, neovisno o zaslonu na kojem se korisnik nalazi. Nakon pritiska F1 u zadanom pregledniku otvara se .html stranica generirana sa linkovima koji vode na izabrani dio tehničke dokumentacije aplikacije. Stranica izgleda kao na slici 9..

![Zaslon – pomoć](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/c00f95e0fb1d1af34e753c9fca6ee0fca51f1b71/Documentation/Slika-9.-HelpDesktop.png)

*Slika 9. Pomoć*

<br>
<br>

# 4. Baza zaposlenika

Klikom na gumb „BAZA ZAPOSLENIKA“ u izborniku, otvara se zaslon za pregled svih zaposlenika u bazi podataka. Ovisno o ulozi i poduzeću kojem korisnik pripada, mogu se vidjeti različiti korisnici u bazi podataka. Tako superadministrator vidi sve zaposlenike svih poduzeća, dok administrator vidi samo zaposlenike koji su dodani njegovom poduzeću.


[![Baza zaposlenika - pregled](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/9.%20Baza%20zaposlenika%20-%20pocetno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/9.%20Baza%20zaposlenika%20-%20pocetno.png)

*Slika 10. Baza zaposlenika – pregled*

<br>

U tablici su prikazani svi zaposlenici koje prijavljeni korisnik može vidjeti sa svim njihovim podacima. Svaki korisnik se može brisati i mijenjati te se može dodati novu zaposlenik za određeno poduzeće.

<br>
<br>

## 4.1.	Brisanje korisnika iz baze

Klikom na bilo koju čeliju u tablici  korisnika, odabire se korisnik u tom redu, kao što je ilustrirano obojanim retkom na slici 9. Korisnik se može obrisati nakon što je odabran, klikom na gumb „OBRIŠI ZAPOSLENIKA“.

Klikom na gumb „OBRIŠI ZAPOSLENIKA“ otvara se dijaloški okvir koji zahtjeva potvrdu prije samog brisanja. Potvrdom, klikom na gumb „Da“, odabrani korisnik se briše iz baze podataka.


[![Baza zaposlenika - brisanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/13.%20Baza%20zaposlenika%20-%20obrisi.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/13.%20Baza%20zaposlenika%20-%20obrisi.png)

*Slika 11. Baza zaposlenika – brisanje korisnika*

<br>

## 4.2.	Dodavanje novog zaposlenika u bazu podataka

Klikom na gumb „DODAJ ZAPOSLENIKA“ moguće je dodati novog zaposlenika u bazu podataka. Prvo se otvara forma za dodavanje, prikazana na slici 11. 
Unutar ove forme potrebno je unijeti sve podatke, sa razlikom da superadministrator može odabrati, iz padajućeg izbornika, kojem poduzeću novi korisnik pripada, dok se ta vrijednost administratoru automatski postavlja na njegovo poduzeće.


[![Baza zaposlenika - dodavanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/10.%20Baza%20zaposlenika%20-%20dodaj%20zaposlenika.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/10.%20Baza%20zaposlenika%20-%20dodaj%20zaposlenika.png)

*Slika 12. Baza zaposlenika – dodavanje korisnika*

<br>
 
Nakon ispunjavanja podataka potrebno je kliknuti na gumb „GENERIRAJ LOZINKU“, kako bi se generirala nasumična lozinka za novog korisnika, lozinka se kasnije može promijeniti. Uspješnom generacijom lozinke, lozinka će se prikazati u polju „LOZINKA“. Tada se treba kliknuti na gumb „DODAJ“ da se izvrši akcija dodavanja. U suprotnom, ako ipak ne želimo dodati korisnika, može se kliknuti gumb „ODUSTANI“.


[![Baza zaposlenika - dodavanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/10.5.%20Baza%20zaposlenika%20-%20popunjeno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/10.5.%20Baza%20zaposlenika%20-%20popunjeno.png)

*Slika 13.  Baza zaposlenika – dodavanje zaposlenika (popunjeno)*

<br>

Ako je dodavanje bilo uspješno, korisniku se ispisuje poruka o uspješnosti. Klikom na „OK“ zatvara se forma za dodavanje i ponovo se otvara forma pregleda svih zaposlenika.


[![Baza zaposlenika - dodavanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/11.%20Baza%20zaposlenika%20-%20dodano.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/11.%20Baza%20zaposlenika%20-%20dodano.png)

*Slika 14. Baza zaposlenika – dodavanje zaposlenika (uspješno)*

<br>

## 4.3.	Izmjena korisnika u bazi
U slučaju da želimo izmijeniti podatke o nekom zaposleniku u bazi podataka, možemo to učiniti odabirom zaposlenika iz tablice te klikom na gumb „IZMIJENI ZAPOSLENIKA“. 
Otvara se forma za izmjenu zaposlenika, identična onoj za dodavanje, gdje su svi podaci o zaposleniku automatski učitani. Promijeniti se mogu svi podaci, ako se radi o superadministratoru, dok administrator može promijeniti sve, osim poduzeća kojemu korisnik pripada.
Klikom na gumb „SPREMI“, spremaju se promjene i zapisuju u bazu podataka. Ako pak ne želimo spremiti promjene možemo kliknuti na gumb „ODUSTANI“, pri čemu se sve promjene brišu.


[![Baza zaposlenika - izmjena zaposlenika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/12.%20Baza%20zaposlenika%20-%20izmijeni.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/12.%20Baza%20zaposlenika%20-%20izmijeni.png)

*Slika 15. Baza zaposlenika – izmjena zaposlenika*

<br>
<br>

# 5. Dodavanje poduzeća
Klikom na gumb „DODAJ PODUZEĆE“ u izborniku otvara se forma za dodavanje poduzeća. Dodavanje poduzeća je funkcionalnost koja je dostupna isključivo superadministratoru. Moguće je dodavanje novih poduzeća u bazu podataka te izmjena i brisanje postojećih poduzeća.	


[![Dodaj poduzeće – pregled poduzeća](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/14.%20Baza%20poduze%C4%87a%20-%20pocetno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/14.%20Baza%20poduze%C4%87a%20-%20pocetno.png)

*Slika 15. Dodaj poduzeće – pregled poduzeća*

<br>
 
## 5.1. Brisanje poduzeća iz baze
Kako biste obrisali poduzeće, prvo je potrebno odabrati jedno poduzeće u tablici poduzeća. Klikom na gumb „OBRIŠI PODUZEĆE“, poduzeće se briše iz baze podataka.

**OPREZ!** *Ova akcija može dovesti do konflikata i neispravnog rada aplikacije za pojedino poduzeće! Prije izvršavanja ove akcije potrebno je kontaktirati developere.*


[![Dodaj poduzeće – brisanje poduzeća](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/13.%20Baza%20zaposlenika%20-%20obrisi.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/13.%20Baza%20zaposlenika%20-%20obrisi.png)
 
*Slika 16. Dodaj poduzeće – brisanje poduzeća*

<br>
 
## 5.2. Dodavanje novog poduzeća u bazu podataka
Ako želite dodati novo poduzeće, potrebno je kliknuti na gumb „DODAJ PODUZEĆE“. Tada se otvara forma za dodavanje poduzeća u koju je potrebno unijeti osnovne podatke o poduzeću. 


[![Dodaj poduzeće – dodavanje (početno)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/15.%20Baza%20poduze%C4%87a%20-%20dodaj%20poduze%C4%87e%20-%20prazno.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/15.%20Baza%20poduze%C4%87a%20-%20dodaj%20poduze%C4%87e%20-%20prazno.png)

*Slika 17. Dodaj poduzeće – dodavanje (početno)*

<br>

[![Dodaj poduzeće – popunjeno](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/19.%20Baza%20poduze%C4%87a%20-%20izmijeni.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/19.%20Baza%20poduze%C4%87a%20-%20izmijeni.png)

*Slika 18. Dodaj poduzeće – popunjeno*

<br>

Nakon popunjava podataka potrebno je kliknuti na gumb „DODAJ“ kako bismo dodali poduzeće, ili ako ipak ne želimo dodati poduzeće, kliknemo na gumb „ODUSTANI“ te se  vraćamo na formu za pregled svih poduzeća.

<br>
U slučaju da želimo dodati poduzeće, prikazuje se poruka da je potrebno dodavanje minimalno jednog administratora za poduzeće. Administrator je potreban poduzeću, kako bi mogao unositi sve potrebne podatke za svoje poduzeće i krenuo koristiti ovu aplikaciju.
Klikom na gumb „OK“ zatvara se forma za dodavanje poduzeća i otvara se forma za dodavanje administratora.


[![Dodaj poduzeće – dodaj administratora](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/16.%20Baza%20poduze%C4%87a%20-%20dodaj%20poduze%C4%87e%20-%20admin.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/16.%20Baza%20poduze%C4%87a%20-%20dodaj%20poduze%C4%87e%20-%20admin.png)

*Slika 19. Dodaj poduzeće – dodaj administratora*

<br>
 
Forma za dodavanje administratora identična je onoj za dodavanje zaposlenika i slijedi istu logiku. Potrebno je popuniti podatke o novom administratoru i odabrati ulogu administratora. 
Klikom na gumb „DODAJ“ u bazu podataka se sprema novi zaposlenik, odnosno administrator, za novokreirano poduzeće.


[![Dodaj poduzeće – dodavanje administratora](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/17.%20Baza%20poduze%C4%87a%20-%20dodaj%20administratora.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/17.%20Baza%20poduze%C4%87a%20-%20dodaj%20administratora.png)

*Slika 20. Dodaj poduzeće – dodavanje administratora*

<br>
 
Nakon uspješnog dodavanja zatvara se forma za dodavanje administratora i otvara forma za pregled svih poduzeća. Ako je unos bio uspješan novo poduzeće trebalo bi biti prikazano u tablici svih poduzeća.


[![Dodaj poduzeće – dodavanje administratora (uspješno)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/18.%20Baza%20poduze%C4%87a%20-%20poduze%C4%87e%20dodano.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/18.%20Baza%20poduze%C4%87a%20-%20poduze%C4%87e%20dodano.png)

*Slika 21. Dodaj poduzeće – dodavanje poduzeća (uspješno)*

<br>
 
## 5.3. Izmjena poduzeća u bazi
Moguće je izmijeniti podatke o poduzeću odabirom istog u tablici poduzeća i klikom na gumb „IZMIJENI PODUZEĆE“. Otvara se forma za izmjenu poduzeća, sa svim podacima o poduzeću, kao prilikom dodavanja. Podaci se proizvoljno mogu mijenjati izmjenom teksta u poljima.
Klikom na gumb „SPREMI“ izmjene se spremaju, dok se klikom na gumb odustani promjene brišu, ne spremaju. 


[![Dodaj poduzeće – dodavanje administratora (uspješno)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/19.%20Baza%20poduze%C4%87a%20-%20izmijeni.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/19.%20Baza%20poduze%C4%87a%20-%20izmijeni.png)

*Slika 21. Dodaj poduzeće – izmijeni poduzeće*


# 6.Novosti i obavijesti
Prva funkcionalnost koja se otvara nakon uspješne prijave korisnika je funkcionalnost novosti i obavijesti. Isto tako klikom na gumb „NOVOSTI I OBAVIJESTI“ u izborniku otvara se početna forma novosti i obavijesti. Kako je sama funkcionalnost zamišljena kao alat komunikacije unutar poduzeća, bilo je vrlo bitno uklopiti responzivnost prikaza obavijesti, te samo interakciju korisnika i forme. Izgled forme je vrlo sličan svakom korisniku, neovisno o kojoj vrsti korisnika se radi.

## 6.1. Novosti i obavijesti - Voditelj/Administrator
U slučaju prijave voditelja ili administrator prikazuje se izgled forme kao na slici 22. Forma automatski prikazuje korisniku obavijesti za njegovo poduzeće, te osvježen prikaz komentara vezanih za odabranu obavijest. Nakon svakog osvježenja prikaza obavijesti ili komentara, selektirani red tablice se prebacuje na prvi red u tablici. 

[![Novosti i obavijesti - početna (voditelj/administrator)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/83e1e9c5428d4850211937f5f7755733204b7504/Documentation/Slika-22-NovostiVoditelj-Admin.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/83e1e9c5428d4850211937f5f7755733204b7504/Documentation/Slika-22-NovostiVoditelj-Admin.png)

*Slika 22. Novosti – Voditelj/Administrator*

Voditelj ili administrator ima mogućnost kreiranja, uređivanja i brisanja obavijesti, međutim ako voditelj selektira obavijest kojoj on nije autor, mogućnosti uređivanja i brisanja nestaju i prikazuje se samo gumb „KREIRAJ OBAVIJEST“. Taj prikaz možemo vidjeti i na slici 22.5.

![Novosti i obavijesti - početna (voditelj/administrator)-noButtons](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/83e1e9c5428d4850211937f5f7755733204b7504/Documentation/Slika-22.5-NovostiVoditelj-Admin-noButtons.png)

*Slika 22.5. Novosti i obavijesti – Voditelj/Administrator-noButtons*

## 6.2 Novosti i obavijesti - Korisnik
U slučaju prijave korisnika uloge zaposlenik, omogućen mu je pregled obavijesti i komentara, ali ne i kreiranje i uređivanje obavijesti. Međutim, korisnik može reagirati na odabranu(selektiranu) obavijest tako da na dnu forme upiše svoj komentar i objavi ga. Korisnik ima pogled u 2 tablice. Tablica s istom obavijesti poduzeća i tablicom komentara odabrane obavijesti. Tablica komentara prikazuje komentare samo odabrane obavijesti ili one prve u listi. Ako obavijest nema komentara prikazuje se prazna tablica kao na slici 22.5.. Na slici 23. vidimo prikaz početne forme zaposlenika.

![Novosti i obavijesti - početna (Korisnik)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/e35ddcc43489b9c5f326acae85e275bdf5a29c6c/Documentation/Slika-23.-NovostiKorisnik.png)

*Slika 23. Novosti i obavijesti - Korisnik*

## 6.3 Novosti i obavijesti - Dodavanje/Mijenjanje obavijesti
Postupak kreiranja nove obavijesti je vrlo jednostavan i intuitivan. Klikom na gumb „KREIRAJ OBAVIJEST“ otvara se nova forma namijenjena kreiranju nove obavijesti koja u sebi sadrži prostor za unos naslova obavijesti i prostor za unos sadržaja obavijesti, prikazano na slici 24..

![Novosti i obavijesti - NovaObavijest](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/c5cd94c7d9c8d9a5a1c3a83de11dd6d14962e17a/Documentation/Slika-24.-Novosti-NovaObavijest.png)

*Slika 24. Novosti i obavijesti - Nova obavijest*

Forma sadrži i dva gumba, gumb „OBJAVI“ i „ODUSTANI“. Klikom na gumb „ODUSTANI“ zatvara se forma i prekida se postupak objave nove obavijesti, a pritiskom na gumb „OBJAVI“ objavljuje se nova obavijest i poruka obavijesti se šalje na svaki korisnički račun poduzeća obavijesti. Međutim, ako jedan ili oboje prostora za naslov i sadržaj nisu ispunjena, forma obavještava korisnika o ne ispunjenim podacima, slika 24.5..

![Novosti i obavijesti - Nova obavijest-Greska](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/c5cd94c7d9c8d9a5a1c3a83de11dd6d14962e17a/Documentation/Slika-24.5.-Novosti-NovaObavijest-Greska.png)

*Slika 24.5. Novosti i obavijesti - Nova obavijest-Greška unosa*

Kod mijenjanja obavijesti prikazuje se forma kao na slici 25. sa jednim gumbom „SPREMI“ i dva prostora za unos sadržaja naslova i sadržaja obavijesti. Klikom na gumb „SPREMI“ forma se vraća na početni zaslon i osvježenim popisom. Obavijest je aktualizirana i osvježena i vrijeme obajve je promijenjeno na vrijeme promjene.


![Novosti i obavijesti - Mijenjanje obavijesti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/d561789c0d9165800cf163dea57f288e054b5739/Documentation/Slika-26.-Novosti-MijenjanjeObavijesti.png)

*Slika 25. Novosti i obavijesti - Mijenjanje obavijesti*

U slučaju brisanja obavijesti sa njom se brišu i komentari te se tablice prikaza obavijesti i komentara vraća na prvu u listi.

## 6.4 Novosti i obavijesti - Komentari
Svakoj ulozi, osim superadministratora, dozvoljeno je objavljivati komentare na njemu vidljive obavijesti, ali korisniku je dozvoljeno izbrisati komentar samo ako je autor istog komentara. Ako korisnik selektira komentar kojem nije on autor, gumb „UKLONI KOMENTAR“ prestaje biti vidljiv.
Korisnik dodaje komentar na način da upiše sadržaj komentara u tomu predviđen prostor. Nakon unosa sadržaja potrebno je kliknuti na gumb „DODAJ KOMENTAR“. Prikaz unosa komentara i raspored oba gumba prikazan je na slici 25..

![Novosti i obavijesti - Komentari](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f060a4fcd8c7d45c84011ba1f0f476303870fefc/Documentation/Slika-25.-Novosti-Komentari.png)

*Slika 26. Novosti i obavijesti - Komentari*

Ako korisnik pokuša objaviti komentar bez sadržaja, odnosno prazan komentar forma će ispisati poruku o potrebnom unosu podataka komentara, kao na slici 26.5.. 

![Novosti i obavijesti - Komentari - Greska](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/d561789c0d9165800cf163dea57f288e054b5739/Documentation/Slika-25.5.-Novosti-Komentari-Greska.png)

*Slika 26.5 Novosti i obavijesti - Komentari - Greska*

## 6.5. Novosti i obavijesti - Prikaz obavijesti
Na formi se nalaze još dva prostora za prikaz naslova i sadržaja selektirane obavijesti. Oni služe za bolji prikaz detalja pojedine obavijesti. U slučaju osvježavanja prikaza prostor se također osvježava i prikazuje sadržaj selektirane(prve u listi) obavijesti, kao na slici 27..

![Novosti i obavijesti - Prikaz obavijesti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/b5fdc8ac39928c6e5bda96a08cb99e97763fa73f/Documentation/Slika-27.-Novosti-PrikazObavijesti.png)

*Slika 27. Novosti i obavijesti - Prikaz obavijest*

# 7. Prodaja
Funkcionalnost Prodaja je složena funkcionalnost u sklopu koje je omogućeno upravljanje proizvodima, poslovnim partnerima, narudžbama, ponudama i radnim nalozima. 

## 7.1 Prodaja - Početni prikaz
Prilikom otvaranja početne forme za prodaju, prikaže se popis proizvoda u poduzeću i četiri gumba na gornjem dijelu forme kojima se pristupa formama za narudžbe, ponude, radne naloge i poslovne partnere. Gumb za otvaranje forme s poslovnim partnerima vidljiv je i dostupan voditelju smjene i administratoru. 

![Prodaja - Početni prikaz](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-28.-Prodaja-PocetniPrikaz.png)

*Slika 28. Prodaja - Početni prikaz*

## 7.2 Prodaja - Proizvodi
Proizvode može pregledavati svatko u poduzeću, dok dodavati i brisati proizvode može samo voditelj. Na formi se nalaze gumbi za dodavanje proizvoda, izmjenu proizvoda i brisanje proizvoda. Ukoliko se klikne na gumb Izbriši proizvod, pojavljuje se forma za potvrdu brisanja proizvoda. 
Na slici 29.1 je prikazana forma za dodavanje proizvoda koja je ista kao i forma za izmjenu proizvoda, no u izmjeni proizvoda se automatski popunjavaju podaci o proizvodu te se omogućuje izmjena.
Klikom na Dodaj proizvod otvara se forma za dodavanje proizvoda gdje je potrebno unijeti sve podatke i kliknuti na gumb Spremi. Ukoliko nisu svi podaci uneseni, aplikacija izbacuje obavijest o nepotpunom unosu. 

![Prodaja - Dodavanje proizvoda](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-29.1.-Prodaja-DodajProizvod.png)

*Slika 29.1. Prodaja - Dodavanje proizvoda*

Klikom na gumb za izmjenu proizvoda otvara se forma identična onoj za unos proizvoda, no u ovom slučaju podaci su već popunjeni i potrebno ih je samo izmijeniti i kliknuti na gumb Spremi.

![Prodaja - IzmjenaProizvoda](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/67b03f340ead87b9362ba69fbd27038bc742cf9f/Documentation/Prodaja%20-%20IzmjenaProizvoda.PNG)

*Slika 29.2. Prodaja - Izmjena proizvoda*

## 7.3 Prodaja - Narudžbe

Na početnoj formi ProdajaForm nalazi se gumb Narudžbe. Klikom na gumb Narudžbe otvara se forma NarudzbaForm gdje se nalazi popis svih narudžbi u sustavu. Promjenom odabranog retka mijenja se popis proizvoda koji se nalaze na odabranoj narudžbi. Ukoliko je narudžba obrađena, a sustav to prepozna po zapisima ponuda (narudžba se smatra obrađenom ako u sustavu postoji ponuda izrađena prema toj narudžbi), dostupan je samo gumb za unos nove narudžbe. Ukoliko narudžba nije obrađena, klikom na nju pojavljuje se gumb za dodavanje ponude prema toj narudžbi ili za brisanje narudžbe. Brisanje narudžbe je moguće samo na narudžbama koje nisu obrađene. Jednom kada je narudžba obrađena, odnosno kada u sustavu postoji ponuda izrađena prema toj narudžbi, narudžba se više ne može obrisati. 

![Prodaja - NarudzbaForm](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/67b03f340ead87b9362ba69fbd27038bc742cf9f/Documentation/Prodaja%20-%20NarudzbaForm.PNG)

*Slika 30. Prodaja - Narudžbe*

Klikom na gumb Dodaj narudžbu na formi NarudzbaForm otvara se nova forma za unos nove narudžbe. 
![Prodaja - Nova narudžba-](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-30.1.-Prodaja-NovaNarudzba.png)

*Slika 30.1. Prodaja - Nova narudžba*

Na formi se najprije unose kupac i napomena te se klikom na gumb Dodaj proizvode na narudžbu otvara drugi dio forme koji služi za unos proizvoda na narudžbu.  Nakon što su uneseni svi podaci o narudžbi, potrebno je kliknuti na gumb Završni narudžbu prilikom čega se provjerava jesu li uneseni proizvodi na narudžbu što je obavezno. Ukoliko proizvodi nisu uneseni na narudžbu, pojavljuje se obavijest o nepotpunom unosu. Klikom na gumb Odustani u bilo kojem trenutku unosa narudžbe, forma za dodavanje narudžbe se zatvara i narudžba se ne sprema u bazu podataka. 
Za unos proizvoda potrebno je odabrati proizvod u padajućem izborniku i upisati količinu. Također, postoji mogućnost brisanja proizvoda s narudžbe.

![Prodaja - Nova narudžba - Dodaj proizvod](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-30.2.-Prodaja-NovaNarudzba-DodajProizvod.png)

*Slika 30.2. Prodaja - Nova narudžba - Dodavanje proizvoda*

## 7.4 Prodaja - Ponude

Na formi ProdajaForm nalazi se gumb za otvaranje forme s ponudama. Forma PonudaForm sadrži popis svih ponuda i popis svih proizvoda na odabranoj ponudi. Klikom na neku drugu ponudu, podaci u tablici s proizvodima se mijenjaju ovisno o ponudi. 

![Prodaja - Ponude](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-31.-Prodaja-Ponude.png)

*Slika 31. Prodaja - Ponude*

Na formi se nalazi gumb Dodaj ponudu, a klikom na Dodaj ponudu aplikacija izbacuje obavijest o dodavanju ponude prikazana na slici 31.1. Dakle, želimo li dodati novu ponudu, aplikacija nas vodi na formu s narudžbama gdje se odabere jedna od neobrađenih narudžbi i izrađuje se ponuda prema toj narudžbi. Klikom na gumb Izradi ponudu prema narudžbi otvara se forma DodajPonuduForm.

![Prodaja - Ponude - Message](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-31.1.-Prodaja-Ponude-Message.png)

*Slika 31.1. Prodaja - Ponude - Message*

Ponuda se može izbrisati samo ako prema njoj nije izrađen radni nalog. 
Ako prema ponudi nije izrađen radni nalog, na ponudi je dostupan gumb Dodaj radni nalog prema ponudi i gumb Izbriši ponudu.

![Prodaja - Ponude - SelectionChanged](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-31.2.-Prodaja-Ponude-SelectionChanged.png)

*Slika 31.2. Prodaja - Ponude - SelectionChanged*

Klikom na gumb Dodaj ponudu otvara se ranije prikazana obavijest te se otvara NarudzbaForm gdje je potrebno odabrati narudžbu prema kojoj će se izraditi ponuda. Na formi s narudžbama potrebno je kliknuti na gumb Dodaj ponudu prema odabranoj narudžbi kako bi se otvorila forma za dodavanje ponude. Forma za dodavanje ponude nalazi se na slici 31.3 gdje je vidljivo kako se podaci o kupcu i datum narudžbe popunjavaju automatski te se ne mogu mijenjati. Proizvodi se dodaju na ponudu klikom na gumb Dodaj proizvod na ponudu. Otvara se dio forme za unos proizvoda gdje se u padajućem izborniku odabire proizvod, upisuje količina i klikom na gumb Dodaj, zapis se dodaje u tablicu Proizvodi na ponudi. Dodavanje ponude završava klikom na Spremi. Zatvara se forma za dodavanje i forma za narudžbe te se otvara forma s ponudama gdje je vidljiv novi zapis. 

![Prodaja - Ponude - DodajRadniNalog](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-31.3.-Prodaja-Ponude-DodajRadniNalog.png)

*Slika 31.3. Prodaja - Ponude - Radni nalog*

## 7.5 Prodaja - Radni nalozi

Klikom na gumb Radni nalozi na formi ProdajaForm otvara se forma s radnim nalozima vidljiva na slici 32. Na formi s radnim nalozima prikazana je tablica sa svim radnim nalozima te dvije tablice na dnu forme u kojima su prikazani materijali i sirovine te proizvodi na drugoj tablici. Radni nalog se može izmijeniti i obrisati. 

![Prodaja - RadniNalozi](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-32.-Prodaja-Ponude-RadniNalozi.png)

*Slika 32. Prodaja - Radni nalozi*

Klikom na gumb Dodaj radni nalog aplikacija izbacuje obavijest vidljivu na slici 32.1. 

![ObavijestDodajNalog](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/4ec7562e02ba4883f020244bcb3a5358ad96f174/Documentation/ObavijestDodajNalog.PNG)

*Slika 32.1 Prodaja - Obavijest za dodavanje radnog naloga*

Nakon što je korisnik primio obavijest o kreiranju radnog naloga otvara se forma s ponudama gdje korisnik odabire ponudu prema kojoj izrađuje radni nalog te nakon odabira klikne na gumb Izradi radni nalog te se otvara forma za kreiranje novog radnog naloga vidljiva na slici 32.2. Podaci o id-u i datumu kreiranja naloga se automatski ispunjavaju dok se kupac preuzima iz ponude kao i proizvodi na nalogu. Materijale i sirovine je potrebno unijeti. 

![DodajRadniNalog](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/4ec7562e02ba4883f020244bcb3a5358ad96f174/Documentation/DodajRadniNalog.PNG)

*Slika 32.2 Prodaja - Dodaj radni nalog*

Klikom na gumb Izmijeni radni nalog otvara se forma za izmjenu radnog naloga gdje su svi podaci već popunjeni i potrebno je samo izmijeniti ono što je potrebno. Klikom na gumb Spremi, sve izmjene se spremaju i forma za izmjenu se zatvara. 

![Prodaja - IzmjeniRadniNalozi](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-32.1.-Prodaja-Ponude-IzmjeniRadniNalog.png)

*Slika 32.3. Prodaja - Izmijeni radni nalog*

Na formi s radnim nalozima postoji gumb Izvještaj radnog naloga. Klikom na taj gumb, otvara se izvještaj o odabranom radnom nalogu u pdf formatu u nekom pregledniku koji je zadan na korisnikovom računalu. Moguće je i spremiti .pdf izvještaj na računalo. 

![Prodaja - Izvjestajradnognaloga](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/67b03f340ead87b9362ba69fbd27038bc742cf9f/Documentation/Prodaja%20-%20IzvjestajRadnogNaloga.PNG)

*Slika 32.4. Prodaja - Izvještaj o radnom nalogu u .pdf formatu*

## 7.6 Prodaja - Poslovni partneri

Na ProdajaForm nalazi se gumb Poslovni partneri. Klikom na taj gumb otvara se forma PoslovniPartneriForm na kojoj se nalazi tablica sa svim poslovnim partnerima. Desno od tablice nalaze se tri gumba. Klikom na gumb Prikaži sve partnere prikazuju se svi poslovni partneri neovisno o vrsti partnera. Klikom na gumb Prikaži kupce prikazuju se samo oni partneri koji imaju status kupca, a klikom na Prikaži dobavljače u tablici se prikazuju samo oni partneri koji su nam dobavljači. 
Klikom na Dodaj partnera otvara se forma za dodavanje poslovnog partnera. 

![Prodaja - Poslovni partneri](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-33.-Prodaja-PoslovniPartneri.png)

*Slika 33. Prodaja - Poslovni partneri*

Ukoliko se na formi za dodavanje poslovnog partnera ne upišu podaci o nazivu i OIB-u, forma vraća grešku u obliku obavijesti da nisu uneseni svi podaci. 

![Prodaja - Dodavanje poslovnih partnera](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/20e738107b858b3646bb71d82c8db6aa7a636e56/Documentation/Slika-33.1.-Prodaja-DodavanjePoslovnogPartnera.png)

*Slika 33.1. Prodaja - Dodavanje poslovnih partnera*


# 8. Godišnji odmori
Klikom na gumb „GODIŠNJI ODMORI“ u izborniku otvara se forma za preglede godišnjih odmora. Postoje dva prikaza godišnjih odmora ovisno o ulozi prijavljene osobe. Pregledom forme sa strane korisnika vide se koji su godišnji odmori odobreni, te mogućnost slanja zahtjeva za godišnji odmor. Pregledom sa voditeljske i administrativne strane vide se zahtjevi za godišnji odmor, mogućnost prihvačanja ili dobijanja istih, te posebni prikaz već potvrđenih ili odbijenih godišnjih odmora.

## 8.1. Godišnji odmori - viditelj / administrator
Kada voditelj otvori formu ima pregled kao na slici X. Njegove mogućnosti su pregled svih prijava za godišnji odmor, te odobravanje ili prihvačanje istih na klik gumba. Svi odbijeni i prihvačeni zahtjevi proslijeđuju se u posebni pregled.

[![Godišnji odmori - početna (voditelj)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/pocetna_godisnjiOdmori(voditelj).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/pocetna_godisnjiOdmori(voditelj).PNG)

*Slika 34. Godišnji odmori - početna (voditelj)*

## 8.2. Godišnji odmori – korisnik
Kada korisnik otvori formu vidi pregled kako je prikazano na slici. Svaki korisnik može pregledavati godišnje odmore koji se prihvačeni, ali samo za svoj odijel, ne i za cijelo poduzeće. 

[![Godišnji odmori - početna (korisnik)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/godi%C5%A1nji%20odmori_pocetnja(korisnik).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/godi%C5%A1nji%20odmori_pocetnja(korisnik).PNG)

*Slika 35. Godišnji odmori - početna (korisnik)*

Kako bi svaki korisnik znao koliko godišnje ima slobodnih dana, koliko je dana iskoristio, te izračun koliko mu je još dana preostalo, napravljen je jednostvani prikaz tih podataka. 

Također, sa glavne forme klikom na gumb „IZRADI ZAHTJEV ZA GODIŠNJI ODMOR“, otvara se pop up prozor na kojemu se popunjavaju podaci za predaju zahtjeva.  Ukoliko korisnik zatraži vše slobodnih dana, a toliko mu nije više preostalo, izbacuje mu se poruka.

[![Godišnji odmori - zatraži zahtjev (korisnik)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/izrada_zahtjevaGodi%C5%A1nji(korisnik).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/izrada_zahtjevaGodi%C5%A1nji(korisnik).PNG)

*Slika 36. Zahtjev za godišnjim odmorom (korisnik)*


# 9. Skladište
Klikom na gumb „SKLADIŠTE“ u izborniku otvara se forma za pregled skladišta. Ovisno o ulozi vide se postavke i mogućnosti. Korisnici imaju pregled tablice stanja skladišta, te pravo zabilježavanja ulaznih i izlaznih stavki.  

## 9.1. Skladište – voditelj / administrator
Kada voditelj pristupi skladištu ima pregled unesenih stvaki koje su ušle ili izašle iz skladišta, te ih može sortirati prema materijalima i sirovinama te gotovim proizodima. Voditelj može unositi stavke na skladište, ali isto unosi i materijale i sirovine koje su naručene. 

[![Skladište - početna (voditelj)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/pocetna_skladiste(voditelj).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/pocetna_skladiste(voditelj).PNG)

*Slika 37. Skladište - početna (voditelj)*

[![Skladište - unos materijala](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/unos_materijala(voditelj).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/unos_materijala(voditelj).PNG)

*Slika 38. Skladište - unos materijala*

[![Skladište - izmjena zapisa materijala](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/izmjena_materijala(voditelj).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/izmjena_materijala(voditelj).PNG)

*Slika 39. Skladište - izmjena zapisa materijala*

## 9.2. Skladište – korisnik
Kada korisnik pristupi formi za skladište, otvara mu se početni pregled svih unesenih stavki na skladišt, te iste te može sortirati prema proizvodima i sirovinama te gotovim proizvodima. 

[![Skladište - početna (korisnik)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/godi%C5%A1nji%20odmori_pocetnja(korisnik).PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/godi%C5%A1nji%20odmori_pocetnja(korisnik).PNG)

*Slika 40. Skladište - početna (korisnik)*

Klikom na gumb „DODAJ STAVKE“ otvara mu se forma za dodavanje ulazne ili izlazne stavke na skladište. 

[![Skladište - unos stavki](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/unos%20stavki%20skladi%C5%A1ta.PNG)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/development/Documentation/unos%20stavki%20skladi%C5%A1ta.PNG)

*Slika 41. Skladište - unos stavki na skladište*

# 10. Statistika
Gumb menija „STATISTIKA“ omogućen je samo voditeljima i administratorima. Kada korisnik pritisne gumb „STATISTIKA“ otvara mu se početni zaslon forme Statistika. Forma je zamišljena kao alat koji pomaže približiti voditelju podatke o poslovanju poduzeća. Korisnik ima u uvid samo analizu njegovog poduzeća, te su mu informacije o drugom poduzeću zabranjene. Na slici 42. možemo vidjeti izgled početnog prikaza forme Statistika. Isto tako, vidimo dva dijela forme. A dio gdje se nalaze: 2 tablice (jedna za prikaz liste proizvoda, druga za listu zapisa skladišta odabranih datuma), 2 kalendara pomoću kojih biramo datume zapisa skladišta i nekoliko različitih gumba koji na klik ispisuju forme koje sadrže selektirani izvještaj. I B dio koji prikazuje sve analitičke podatke o poslovanju poduzeća, uključujući i grafikon o prodanim proizvodima po mjesecima za tekuću godinu.


![Statistika - početna](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/2e3d7c607747b131a8ed7a75bd5a106b31b86f4a/Documentation/Slika-42-Statistika-PocetniZaslon.png)

*Slika 42. Statistika - početni prikaz*

## 10.1 Statistika - Izvještaji
Moguće je prikazati 2 vrste izvještaja. Gumbi „LISTA PROIZVODA“ i „LISTA ZAPISA ODABRANIH ZAPISA“ omogućuju prikaz svih elemenata u listi sa svojim pojedinim detaljima. Lista proizvoda se sastoji od naziva, šifre, specifikacije i cijene svih proizvoda poduzeća, dok lista zapisa skladišta sadrži sve zapise koji se nalaze u intervalu odabranih datuma. Na početku pokretanja forme tablica prikazuje zapise na početno postavljenim datumima(14.4.2020. - 15.4.2022.). Nakon promjene bilo kojeg datuma prikaz se osvježi i aktualizira se popis zapisa skladišta. Lista zapisa skladišta sadrži osnovne informacije o svim zapisima, a to su: id, vrsta, naziv, količina i je li zapis izdan(true/false). Na sljedećim slikama 43.1. i 43.2. prikazani su navedeni izvještaji. Klikom na gumb za prikaz izvještaja prvo se prikazuje forma sa prikazom izvještaja, te svaka forma sadrži i gumb „SAVE PDF“ koji klikom otvara izvještaj u pdf formatu zadanog preglednika korisnika. Na slici je s lijeve strane prikazana forma, a s desne strane izvještaj u pdf obliku nakon klika gumba „SAVE PDF“. 


![Statistika - izvještaji listi proizvoda](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/2e3d7c607747b131a8ed7a75bd5a106b31b86f4a/Documentation/Slika-43.1-Statistika-Izvje%C5%A1tajiListiProizvoda.png)

*Slika 43.1. Statistika - izvještaji listi proizvoda*


![Statistika - izvještaj listi zapisa](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/2e3d7c607747b131a8ed7a75bd5a106b31b86f4a/Documentation/Slika-43.2-Statistika-Izvje%C5%A1tajiListiZapisa.png)

*Slika 43.2. Statistika - izvještaji listi zapisa*

Gumbi „IZVJEŠTAJ ODABRANOG PROIZVODA“ i „IZVJEŠTAJ ODABRANOG ZAPISA“ nude uvid u izvještaj selektiranog proizvoda ili zapisa unutar tablice prikaza(Data Grid View). Kod izvještaja odabranog proizvoda korisnik odabire proizvod, te mu izvještaj prikazuje osnovne podatke o odabranom proizvodu i listu svih zapisa skladišta sa odabranim proizvodom. Tablice u izvještajima dolaze sa dodatnim informacijama na dnu, kao na primjer u izvještaju odabranog proizvoda prikazana je ukupna cijena zapisa skladišta, ukupna količina izdanih i ukupna količina neizdanih proizvoda. Formu i izvještaj odabranog proizvoda prikazan je na slici 44.1.. Kod izvještaja odabranog zapisa prikazuju se generalne informacije o zapisu, te svi podaci o materijalu ili proizvodu na zapisu skladišta. Izvještaj prikazuje količinu i cijenu na zapisu te prema tome prikazuje i ukupnu cijenu materijala ili proizvoda na zapisu skladišta kao prikazano na slici 44.2.. Na svakoj slici forma izvještaja nalazi se na lijevoj, a izvještaj u pdf formatu na desnoj strani slike.


![Statistika - izvještaj odabranog proizvoda](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/2e3d7c607747b131a8ed7a75bd5a106b31b86f4a/Documentation/Slika-44.1.-Statistika-Izvje%C5%A1tajOdabranogProizvoda.png)

*Slika 44.1. Statistika - izvještaj odabranog proizvoda*

![Statistika - izvještaj odabranog zapisa skladista](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/2e3d7c607747b131a8ed7a75bd5a106b31b86f4a/Documentation/Slika-44.2.-Statistika-Izvje%C5%A1tajOdabranogZapisa.png)

*Slika 44.2. Statistika - izvještaj odabranog zapisa*

## 10.2 Statistika - Podaci o poduzeću
Svakom voditelju ili administratoru na dnu forme prikazani su podaci o poduzeću. Sa desne strane vidimo različite parametre poslovanja i proizvodnje. Podaci sadrže broj završenih i nezavršenih radnih naloga, postotak završenih naloga, količine naručenih proizvoda, proizvoda u proizvodnji i izdanih proizvoda, te postotak brzine proizvodnje(omjer proizvedenih i naručenih proizvoda). S lijeve strane forme prikazan je graf prodanih, odnosno u našem slučaju izdanih proizvoda za tekuću godinu. Svaki stupac obilježava jedan mjesec u godini. Cijeli prikaz forme prikazan je na slici 45..

![Statistika - podaci o poduzeću](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/ad18894659556d65a4b61e361ac220d87471c993/Documentation/Slika-45.-Statistika-PrikazPodatakaPoduzeca.png)
*Slika 45. Statistika - podaci o poduzeću*

# 11. Raspored smjena

Forma za raspored smjena kod uloge voditelja sastoji se od tablice u kojoj su prikazani svi uneseni zapisi smjene. Zapis smjene sastoji se od zaposlenika, datuma rada i smjene koju taj zaposlenik radi tog datuma. Na slici 46. prikazan je zaslon početne forme rasporeda smjena za voditelja. Prikaz voditelju za razliku od prikaza korisniku ima mogućnost filtriranja zapisa smjena i prema datumu i prema zaposleniku te gumb za dodavanje smjene i brisanje zapisa smjene.

![RasporedSmjena - RasporedFormVoditelj](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/ca5a1d300803bd982b33b7b05a0226adef4b2c72/Documentation/RasporedSmjena%20-%20RasporedFormVoditelj.PNG)

*Slika 46. Raspored smjena - prikaz voditelju*

Forma za raspored smjena omogućava korisniku pregled smjena samo i isključivo za sebe, dok voditelj vidi sve zaposlenike svog odjela i njihove smjene. Također, korisnik ima mogućnost ispisa rasporeda u pdf formatu. Korisnik može filtrirati svoj raspored prema datumu, isto kao i voditelj. 

![RasporedSmjena - RasporedFormZaposlenik](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/ca5a1d300803bd982b33b7b05a0226adef4b2c72/Documentation/RasporedSmjena%20-%20RasporedFormZaposlenik.PNG)

*Slika 47. Raspored smjena - prikaz korisniku*

Na slici 48. prikazana je forma za dodavanje novog zapisa smjene. Iz padajućeg izbornika odabire se zaposlenik, iz izbornika datuma odabire se datum te se označi smjena na koju se zapis odnosi i klikom na gumb Spremi završava se proces dodavanja novog zapisa smjene. 

![RasporedSmjena - DodajSmjenuForm](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/ca5a1d300803bd982b33b7b05a0226adef4b2c72/Documentation/RasporedSmjena%20-%20DodajSmjenuForm.PNG)

*Slika 48. Raspored smjena - forma za dodavanje novog zapisa smjene*


