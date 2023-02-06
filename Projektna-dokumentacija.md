# Software Requirements Specification

## 1. UVOD 

### Opis poduzeća
Tiskara *HON-ING d.o.o.* privatno je poduzeće koje se bavi proizvodnjom fleksibilne ambalaže. Poduzeće nudi usluge savjetovanja, grafičke pripreme, izradu uzorka, tisak, te dorade i kontrole kvalitete. Poduzeće se nalazi u Krapinsko-zagorskoj županiji, u mjestu Vrankovec. Proizvodnja se bazira na tehnikama FLEXO tiska I OFFSET tiska. 
U poduzeću se na najvišoj razini nalaze dva direktora koji su ujedno i vlasnici poduzeća, te se oni odgovorni za planiranja, postavljanje ciljeva i delegiranja. U suradnji s voditeljima odjela, prenose im svoje strategije, te se tako upravlja cijelim poslovanjem. Direktori surađuju sa dobavljačima i kupcima na način da su prisutni tokom sastanaka i dogovora, te prezentacija.
Na razini upravljanja nalaze se voditelji odijela koji donose odluke vezane za odvijanje posla unutar njihovog odijela. U slučaju da se dogodi nešto neočekivano unutar njihovog odijela, radnici ih kontaktiraju te rješavaju probleme ili daju upute za rješavanje problema. Kod donošenja važnih odluka koje su povezane sa poslovnim procesima i aktivnostima u poduzeću, direktor se uvijek konzultira sa voditeljima odjela iako oni nemaju pravo odlučivanja.
Ispod voditelja u poduzeću se radnici koji su operativna razina poduzeća. Oni od svojih voditelja dobivaju smjernice i prema njima obavljaju posao. Svaki voditelj određuje kojem će radniku zadati koji posao i kada ga radnik bude trebao izvršiti. 
Poduzeće se dijeli na osam organizacijskih jedinica, a one su: Prodaja, Nabava, Proizvodnja, Skladište, Servis, Kontrola, Računovodstvo i Uprava. 

<br/>

## 2. Opis sustava
U ovom poglavlju opisana jest definicija sustava, vrste korisnika koje će koristiti sustav, njegove ciljeve i primjenu. Sustavom se smatra aplikacija **Honingion**, svi njeni sudionici i popratna infrastruktura koja je potrebna za adekvatno i efikasno ispunjenje ciljanih zahtjeva klijenta.

### 2.1 Definicija sustava
**Honingion** jest interna aplikacija za poduzeće HON-ING d.o.o. čija je svrha olakšavanje izvršavanja zadataka zaposlenicima, poboljšavanje komunikacije unutar poduzeća te praćenje administrativnih poslova voditelja poduzeća. Desktop aplikacija omogućavati će prijavu za četiri vrste zaposlenika: *Superadministratora* (van poduzeća), *Administrator*, *Voditelj* i *Korisnik*. Primijetimo kako posljednje tri uloge odgovaraju pozicijama unutar poduzeća, dok je uloga *Superadministratora* van poduzeća. Iako je trenutna namjena ove aplikacije za korištenje poduzeću HON-ING d.o.o., postoji mogućnost širenja klijenata, tj. novih poduzeća, koji će moći koristiti jednaku bazičnu platformu ovog sustava, uz dodavanje specifičnih zahtjeva.


### 2.2 Ciljevi
Ciljevi ovog sustava su sljedeći:
* Pružiti korisnicima poduzeća HON-ING d.o.o. platformu za olakšavanje poslovanja, praćenje događaja i obavještavanje, kako zaposlenicima tako i voditeljima poduzeća.
* Omogućiti korisnicima ove aplikacije prijavu i korištenje usluga koje su neophodne za obavljanje rada te usluge koje služe olakšavanju praćenja rada zaposlenicima.
* Omogućiti praćenje godišnjih odmora i slobodnih dana zaposlenika te prijavljivanje istih.
* Omogućiti praćenje robe na skladištu, odnosno njena unosa/izlaza.
* Omogućiti voditeljima poduzeća statistički pregled nad poslovanjem cjelokupnog poduzeća, u cilju poboljšavanja poslovanja.
* Omogućiti unos i praćenje zahtjeva klijenata te usluga koje se nude.
* Omogućiti ažurno obavještavanje o bitnim događanjima unutar poduzeća.
* Omogućiti administratorima upravljanje nad ulogama zaposlenika, odnosno zadavanja funkcionalnosti kojima mogu pristupati.
* Omogućiti voditeljima odjela praćenje odjela, i zaposlenika unutar odjela, za koji su zaduženi.
* Omogućiti Superadministratoru pregled nad poduzećima te dodavanje istih.


### 2.3 Primjena
Primjena sustava proizlazi iz zahtjeva klijenta, odnosno ciljeva samog sustava. Svi korisnici imati će mogućnost prijave u sustav vlastitim korisničkim imenom i lozinkom. Sustav će prepoznati koja je njihova uloga te sukladno tome otvoriti formu sa funkcionalnostima kojima su ovlašteni pristupiti. *Superadministrator* će imati zasebnu formu u kojoj će imati pregled nad svim poduzećima koji su uneseni u bazu te mogućnost dodavanja, odnosno brisanja, istih. Dodatno, za svako poduzeće imati će pregled nad korisnicima unutar poduzeća, radi mogućnosti dodavanja administratora. Zaposlenici, odnosno *korisnici*, imati će mogućnost pregledavati sve obavijesti koje su poslane od strane *Administratora* ili *Voditelja*, a bitne su za samo poduzeće i/ili zaposlenike. Ovisno o odjelu kojemu su dodijeljeni, biti će omogućene, odnosno onemogućene, specifične funkcionalnosti za taj odjel, kao što su *Skladište* ili *Prodaja*. Kako bi se olakšalo praćenje godišnjih odmora i smjena, radnici će imati pregled nad istima uz mogućnost zabilježavanja kada bi željeli iskoristiti svoj godišnji odmor. *Voditelji* će također biti raspodijeljeni prema odjelu kojemu pripadaju. Svaki *voditelj* zadužen je za jedan odjel i sve zaposlenike unutar tog odjela, stoga ima mogućnost odobravanja/neodobravanja traženih godišnjih odmora svojih zaposlenika. Također, *voditelji* imaju pregled nad specifičnostima vezanim za svoj odjel, pregled svih svojih zaposlenika te mogućnost objavljivanja novosti. *Administrator* nije dodijeljen nekom od odjela, već može pristupati svim dosad spomenutim funkcionalnostima *korisnika* i *voditelja*. *Administratori* će u kontekstu ovog poduzeća biti njegovi poslovođe koji imaju pregled nad svim zaposlenicima poduzeća, detaljnim statistikama vezanim uz pojedine odjele te mogućnošću uređivanja svih spomenutih dijelova poduzeća.

### 2.4 Uloge korisnika sustava
U ovome sustavu sudjeluju četiri vrste korisnika, odnosno četiri različite uloge, a to su: *Superadministrator*, *Administrator*, *Voditelj* i *Korisnik*.

Uloga Superadministrator
* Superadministrator prijavljuje se vlastitim korisničkim imenom i lozinkom u formi za prijavu. Ulaskom u sustav prikazuje mu se pregled nad svim poduzećima, te mogućnost kreiranja novog poduzeća. Upisuje osnovne podatke o poduzeću te dodaje administratore u sustav kako bi oni mogli kasnije dodavati svoje zaposlenike. 

Uloga Korisnik
* Korisnik se prijavljuje u sustav dobivenom lozinkom i korisničkim imenom. Sustav prepoznaje njegovu ulogu i odjel kojemu je dodijeljen te prema tomu ima omogućene samo one funkcionalnosti koje su potrebne za njegov odjel. Svaki Korisnik ima mogućnost pregleda novosti, te pregleda rasporeda godišnjih odmora i blagdana.

Uloga Voditelj
* Voditelj se prijavljuje vlastitim korisničkim imenom i lozinkom unutar forme za prijavu. Sustav prepoznaje njegovu ulogu i odjel za koji je zadužen te mu uz sve funkcionalnosti koje ima Korisnik dodaje još nekoliko. Voditelj koji je od strane Administratora postavljen za određeni odjel, u mogućnosti je uređivati podatke o svom odjelu, ima pregled svih zaposlenika unutar odjela te može slati Novosti cijelom poduzeću. 

Uloga Administrator
* Administrator se prijavljuje u sustav pomoću dobivene lozinke i korisničkog imena. Sustav ga prepoznaje kao administratora te mu omogućava sve funkcionalnosti ove aplikacije, izuzev superadministratorskih. Dodaje nove zaposlenike, dodjeljuje im uloge i postavlja ovlasti. Omogućen mu je pregled cijelog poduzeća, svih korisnika, te dodatnih statistika vezanih uz poslovanje poduzeća. 
<br/>

Spomenute uloge sa temeljnim funkcionalnostima prikazane su dijagramom slučajeva korištenja na slici 1. Pojedinačne uloge označene su različitim bojama te je vidljivo kojim funkcionalnostima će pojedine uloge moći pristupati unutar aplikacije.

[![Generalni dijagram slučajeva korištenja](https://raw.githubusercontent.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/master/Documentation/Generalni%20Use%20Case.jpg?token=ABOHLZI3RJPUFFRKCQ2AX2TA2CJLG)](https://raw.githubusercontent.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/master/Documentation/Generalni%20Use%20Case.jpg?token=ABOHLZI3RJPUFFRKCQ2AX2TA2CJLG)

*Slika 1. Generalni Dijagram slučajeva korištenja*

<br/>

## 3. Podatkovni zahtjevi
U ovome poglavlju biti će opisani ulazni i izlazni skupovi podataka, koji predstavljaju podatke koje sustav razmjenjuje s okolinom preko sučelja, te ERA model podataka sustava. U sljedećem poglavlju biti će detaljno objašnjeni ulazno-izlazni tokovi podataka ovisno o funkcionalnostima kojima pripadaju.
<br/>

[![ERA](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/ERA.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/ERA.jpg)

*Slika 2. ERA model aplikacije Honingion*
<br/>

U nastavku su opisani svi entiteti iz ERA modela sa slike 1 i objašnjeno je značenje pojedinih atributa.

### 3.1. Korisnici
Atribut	| Objašnjenje
------- | ------------
id | Jedinstveni identifikacijski broj korisnika sustava. 
ime | Ime korisnika.
prezime	| Prezime korisnika.
OIB | Osobni identifikacijski broj korisnika.
adresa | Kućna adresa korisnika.
email | E-mail adresa korisnika.
kontaktBroj | Mobilni broj korisnika.
prebivaliste | Mjesto prebivališta korisnika, vanjski ključ na atribut *id* unutar entiteta *Gradovi*.
uloga | Vrsta uloge korisnika: korisnik može imati ulogu korisnika superadministratora, administratora, voditelja ili zaposlenika. *uloga* je vanjski ključ na atribut *id* unutar entiteta *Vrste_korisnika*.
korisnickiRacun	| Služi za dohvaćanje korisnikove lozinke spremljene u zasebnoj tablici. Vanjski ključ na atribut *id* unutar entiteta *Korisnicki_racuni*.
odjel | Pripadajući odjel u kojem je zaposlen zaposlenik. Vanjski ključ na atribut *id* unutar entiteta *Odjeli*.
poduzece | Pripadajuće poduzeće kojem pripada odjel. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.

### 3.2 Korisnicki_racuni
Služi za spremanje lozinke korisnika u zasebnu tablicu radi sigurnosti. 
Atribut	| Objašnjenje
------- | ------------
id | Jedinstveni identifikacijski broj korisničkog računa, primarni je ključ koji se veže na vanjski ključ *korisnickiRacun* u entitetu *Korisnik*.
lozinka	| Jedinstvena tajna lozinka za korisnički račun kojom se korisnik prijavljuje u sustav.

### 3.3 Vrste_korisnika
Trenutno postoje četiri vrste korisnika: *superadministrator*, *administrator*, *voditelj* i *korisnik*.
Atribut	| Objašnjenje
------- | ------------
id | Jedinstveni identifikacijski broj vrste korisničkih računa. 
uloga | Naziv uloge korisnika. 

### 3.4 Odjeli
Atribut	| Objašnjenje
------- | ------------
id | Jedinstveni identifikacijski broj odjela. 
naziv | Naziv odjela unutar poduzeća. 
opis | Kratak opis samog odjela, aktivnosti koje se događaju unutar njega te eventualne zabilješke od strane poslovođa, odnosno upravnog tijela poduzeća.
poduzece | Pripadajuće poduzeće kojemu pripada odjel. Ovaj atribut jest vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.

### 3.5 Gradovi
Atribut	| Objašnjenje
------- | ------------
id | Jedinstveni identifikacijski broj mjesta. 
naziv | Naziv mjesta. 
postanskiBroj | Poštanski broj mjesta.

### 3.6 Poduzeca
Atribut	| Objašnjenje
------- | ------------
Id | Jedinstveni identifikacijski broj poduzeća.
OIB | Jedinstveni identifikacijski broj pravnog subjekta.
naziv | Naziv poduzeća. 
voditelj | Ime i prezime poslovođe pravnog subjekta.

### 3.7. Slobodni_dani
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj slobodnih dana.
korisnik | Pripadajući korisnik nekog poduzeća. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
slobodniDani | Broj slobodnih dana koje zaposlenik ima na raspolaganju.
iskoristeniDani | Iskorišteni slobodni dani koje je zaposlenik iskoristio.

### 3.8. Godisnji_odmori
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj godišnjeg odmora.
korisnik | Pripadajući korisnik nekog poduzeća. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
datumOd | Datum početka godišnjeg odmora.
datumDo | Datum završetka godišnjeg odmora.
odobrio | Osoba koja je odobrila ili odbila zatraženi godišnji odmor. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
odobreno | Atribut koji ima dva stanja: odobreno i odbijeno.

### 3.9. Mjerne_jedinice
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj mjerne jedinice.
naziv | Naziv mjerne jedinice.
oznaka | Oznaka mjerne jedince.

### 3.10. Poslovni_partneri
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj poslovnog partnera.
imePoduzeca | Naziv poduzeća koje je naručilo ili dobavilo proizvode (poslovni partner).
OIB | Osobni identifikacijski broj poduzeća.
imeDirektora | Ime direktora poduzeća (poslovnog partnera).
prezimeDirektora | Prezime direktora poduzeća (poslovnog partnera).
kontaktBroj | Broj za kontaktiranje poduzeća (poslovnog partnera).
email | E-mail poslovnog partnera.
adresa | Adresa poslovnog partnera.
mjesto | Mjesto u kojemu je smješten poslovni partner. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Gradovi*.
poduzece | Pripadajuće poduzeće kojemu pripada poslovni partner. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.
vrstaPartnera | Označava je li partner kupac ili dobavljač. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Vrste_partnera*.

### 3.11. Vrste_partnera
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj dobavljača.
naziv | Naziv vrste partnera. 

### 3.12. Zapisnici_skladista
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj zapisnika skladišta.
proizvod | Pripadajući proizvod koji se zabilježava u zapisnik skladišta. Ako se zapisnik skladišta odnosi na materijal ili sirovinu, tada je ovaj atribut null. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Proizvod*.
materijal | Pripadajući materijal koji se zabilježava u zapisnik skladišta. Ako se zapisnik skladišta odnosi na gotov proizvod, tada je ovaj atribut null. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Materijali_i_sirovine*.
kolicina | Količina izdanih/primljenih stavki.
datumVrijeme | Datum preuzimanja/izdavanja stavki.
izdano | Je li stavka izdana ili preuzeta. 
zabiljezio | Zaposlenik koji je zabilježio stavku zapisnika skladišta. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.

### 3.13 Materijali_i_sirovine
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj materijala ili sirovine.
naziv | Naziv materijala ili sirovine. 
mjernaJedinica | Mjerna jedinica proizvoda. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Mjerne_jedinice*.
kolicina | Količina materijala ili sirovine na zalihi u skladištu.
poslovniPartner | Dobavljač od kojeg smo dobavili materijal ili sirovinu. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poslovni_partneri*.
specifikacije | Posebne osobine materijala ili sirovine. 
poduzece | Poduzece kojem pripada materijal ili sirovina. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.

### 3.14 Proizvodi
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj proizvoda. 
naziv | Naziv proizvoda.
specifikacije | Posebne osobine proizvoda, kao npr. oblik, dimenzije, potrebni posebni materijali.
cijena | Jedinična cijena proizvoda. 
poduzece | Poduzeće kojem pripada proizvod. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.


### 3.15 Smjene
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj smjene.
naziv | Naziv smjene.
pocetno_vrijeme | Vrijeme početka rada smjene.
zavrsno_vrijeme | Vrijeme završetka rada smjene. 
poduzece | Pripadajuće poduzeće kojemu pripadaju dobavljači. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.

### 3.16 Rasporedi_smjena
Atribut | Objašnjenje
------- | -----------
korisnik | Pripadajući zaposlenik kojemu pripada raspored smjene. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
datum | Datum rada smjene.
smjena | Pripadajuća smjena u kojoj će zaposlenik raditi na naveden datum. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Smjene*.

### 3.17 Narudzbe
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj narudžbe.
kupac | Pripadajući kupac koji je poslao narudžbu. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poslovni_partneri*.
datum | Datum slanja narudžbe. 
napomena | Posebne napomene od strane kupca. 
poduzece | Pripadajuće poduzeće kojemu pripada narudžba. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Poduzeca*.

### 3.18 Proizvodi_na_narudzbi
Atribut | Objašnjenje
------- | -----------
proizvod | Proizvod koji se nalazi na narudžbi. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Proizvodi*.
narudzba | Narudzba na kojoj se nalazi navedeni proizvod. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Narudzbe*.
kolicina | Količina proizvoda koji se nalazi na narudžbi. 

### 3.19 Ponude
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj ponude. 
narudzba | Narudzba prema kojoj je napravljena ponuda. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Narudzbe*.
korisnik | Zaposlenik koji je izradio ponudu. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*. 

### 3.20 Proizvodi_na_ponudi
Atribut | Objašnjenje
------- | -----------
ponuda | Ponuda na kojoj se nalaze proizvodi. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Ponude*. 
proizvod | Proizvod koji se nalazi na ponudi. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Proizvodi*. 
kolicina | Količina proizvoda na ponudi. 
jedinicnaCijena | Jedinična cijena proizvoda koja je različita za svakog kupca, ovisno o količini i ugovorom dogovorenom popustu. 

### 3.21 Radni_nalozi
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj radnog naloga. 
korisnik | Zaposlenik zadužen za ispunjenje radnog naloga. Ovaj atribut ima vrijednost null dokle god radni nalog nije ispunjen. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
datumIzdavanja | Datum izdavanja radnog naloga.
datumIzvrsenja | Datum izvršenja radnog naloga od strane zaposlenika. Ovaj atribut ima vrijednost null dokle god radni nalog nije ispunjen.
ponuda | Ponuda iz koje je kreiran radni nalog. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Ponude*.

### 3.22 Materijali_na_nalogu
Atribut | Objašnjenje
------- | -----------
radniNalog | Radni nalog na kojem se nalazi materijal. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Radni_nalozi*.
materijal | Materijal koji se nalazi na radnom nalogu. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Materijali_i_sirovine*.
kolicina | Količina materijala koji se nalazi na radnom nalogu. 

### 3.23 Obavijesti
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj obavijesti.
naslov | Naslov obavijesti.
sadrzaj | Sadržaj obavijesti odnosno tekst obavijesti.
datumVrijeme | Datum i vrijeme postavljanja obavijesti.
poduzece | Pripadajuće poduzeće kojemu pripada obavijest. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.
autor | Pripadajuće ime korisničkog računa obavijesti. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.

### 3.24 Komentari
Atribut | Objašnjenje
------- | -----------
id | Jedinstveni identifikacijski broj komentara.
sadrzajKomentara | Sadržaj komentara odnosno tekst komentara.
datumVrijeme | Datum i vrijeme postavljanja komentara.
obavijest | Pripadajuća obavijest kojemu pripada komentar. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Obavijesti*.
autorKomentara | Pripadajući korisnički račun komentara. Ovaj atribut je vanjski ključ na primarni ključ *id* u entitetu *Korisnici*.

<br/>

## 4. FUNKCIONALNI I NEFUNKCIONALNI ZAHTJEVI
U ovom poglavlju definirati će se funkcionalni i nefunkcionalni zahtjevi sustava, te će biti opisani. 

### 4.1 Funkcionalni zahtjevi 
Svaka funkcionalnost koja će biti dio aplikacije biti će opisana u ovom poglavlju. ...

#### 4.1.1. Prijava u sustav (Žan Žlender)
Funkcionalnost prijave služi autentifikaciji korisnika aplikacije **Honingion**, odnosno zaposlenika tvrtke HON-ING d.o.o. Prilikom dodavanja poduzeća u sustav, *superadministrator* dodaje glavnog *administratora* poduzeća te mu dodjeljuje korisničko ime i lozinku. Podaci za prijavu ostalih zaposlenika biti će im pruženi od strane *administratora*. Nakon unosa podataka provjera se ispravnost istih u bazi podataka. U slučaju da su podaci ispravni, provjerava se uloga korisnika te se otvara glavna forma sa funkcionalnostima koje su u skladu sa ulogom.
<br/>

##### Podatkovni tok

Prilikom registracije korisnika moraju se unijeti svi podaci korisnika, pri čemu valja primijetiti kako je sam korisnik povezan sa drugim entitetima, kao što je vidljivo na ERA dijagramu na slici 2. U slučaju za prijavu nisu potrebni svi podaci korisnika, korisnik unosi samo korisničko ime i lozinku. Zatim se iz baze podataka dohvaćaju svi potrebni podaci o korisniku, u slučaju uspješne prijave. Prema tome iz entiteta *Korisnik* biti će potrebni sljedeći podaci:

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | ---------------
Podaci za prijavu | Id, Ime, Prezime, OIB, Adresa, Prebivaliste, PostanskiBroj, Email, KontaktBroj, Uloga, KorisnickiRacun, Odjel, Poduzece | Unos od strane administratora | Forma za prijavu korisnika | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o ishodu registracije

Format podataka: 
- Id – do 10 brojevnih znakova
- Ime – do 255 abecednih znakova
- Prezime – do 255 abecednih znakova 
- OIB – točno 12 brojevnih znakova zapisanih u tekstualnom obliku
- Adresa - do 255 abecednih znakova
- Prebivaliste - do 10 brojevnih znakova
- Email - do 255 abecednih i dodatnih znakova
- KontaktBroj - do 255 znakova i/ili brojeva
- Uloga – do 10 brojevnih znakova
- KorisnickiRacun - do 10 brojevnih znakova
- Odjel - do 10 brojevnih znakova
- Poduzece - do 10 brojevnih znakova 
<br/>

Zatim, iz entiteta *Korisnicki_racun*, kako bismo saznali da li je unesena lozinka ispravna, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | ---------------
Podaci korisni o korisničkom računu | Id, Lozinka | Unos od strane administratora | Forma za prijavu korisnika | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o ispravnosti unesene lozinke.

Format podataka: 
- Id – do 10 brojevnih znakova
- Lozinka - do 255 znakova<br/>
<br/>

Zatim iz entiteta *Vrsta_korisnika*, kako bismo saznali ulogu korisnika, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | ---------------
Podaci o vrsti računa | Id, Naziv | Unos od strane administratora | Forma za prijavu korisnika | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o vrsti korisnika.

Format podataka: 
 - Id – do 10 brojevnih znakova
 - Naziv - do 255 znakova<br/>
<br/>

Zatim iz entiteta *Poduzece*, kako bismo saznali kojem poduzeću korisnik pripada, preuzimamo:
 
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | ---------------
Podaci o poduzeću | Id, OIB, Naziv, Voditelj | Unos od strane superadministratora | Forma za prijavu korisnika | Svi alfanumerički znakovi | Broj znakova| Povratna poruka o poduzeću.

Format podataka: 
 - Id – do 10 brojevnih znakova
 - Naziv - do 255 znakova
 - OIB - točno 12 brojevnih znakova zapisanih u tekstualnom obliku
 - Voditelj - do 255 znakova
<br/>

Konačno, iz entiteta *Odjel*, kako bismo saznali kojem odjelu zaposlenik pripada, preuzimamo: 
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | ---------------
Podaci o Odjelu	| Id, Naziv, Opis, Poduzece | Unos od strane administratora | Forma za prijavu korisnika | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o nazivu odjela.

Format podataka: 
 - Id – do 10 brojevnih znakova
 - Naziv - do 255 znakova
 - Opis - do 255 znakova
 - Poduzece - do 10 brojevnih znakova
<br/>


#### 4.1.2. Administracija korisnika (Žan Žlender)
...

#### 4.1.3. Upravljanje ulogama (Žan Žlender)
Superadministrator nakon dodavanja poduzeća, dodaje administratora/e za to poduzeće. Administrator od tog trenutka može upravljati svim funkcionalnostima aplikacije, izuzev superadministratorskih funkcionalnosti. Jedna od funkcionalnosti je mogućnost dodavanja uloga svim zaposlenicima unutar poduzeća. Iz pregleda svih zaposlenika može odabrati pojedine te im zadati jednu od tri raspoložive uloge: *administrator*, *voditelj* ili korisnik. Prilikom zadavanja uloge, ako se radi o voditelji ili zaposleniku, potrebno je dodati i kojemu odjelu pripadaju. 

##### Podatkovni tok

Pri izvršavanju navedene funkcionalnosti koriste se entiteti: *Korisnici*, *Odjeli*, *Poduzeca*, *Vrste_korisnika* i *Korisnicki_racuni*, kao što je opisano u točki 4.1.1.


#### 4.1.4. Raspored smjena zaposlenika (Helena Potočki)

Funkcionalnost rasporeda smjena zaposlenika odnosi se na sučelje u kojem korisnik (voditelj odjela) unosi raspored smjena koji će tada biti vidljiv određenom korisniku (zaposleniku). Svaki zaposlenik ima uvid u isključivo svoj raspored, dok voditelj odjela vidi sve unesene rasporede za svoj odjel. Administrator ima mogućnost pregleda cijelog rasporeda, no ne može dodavati ili uređivati raspored. Za svaku stavku rasporeda unosi se zaposlenik, datum i smjena. Za smjenu je kreirana posebna tablica u koju voditelj odjela unosi smjene, ovisno o tome koje se smjene na tom odjelu odrađuju (neki odjeli rade noćne smjene). Za svaku smjenu potrebno je unijeti naziv smjene, vrijeme početka i vrijeme završetka smjene. Voditelj ima mogućnost slanja rasporeda zaposleniku putem e-maila u obliku PDF-a.

##### Podatkovni tok
Voditelj najprije mora definirati smjene za svoj odjel u tablici Smjene prilikom čega unosi naziv smjene, vrijeme početka i vrijeme završetka smjene. Kada su definirane smjene, mogu se unositi rasporedi. Voditelj smjene unosi raspored za zaposlenike na svom odjelu. Za svaku stavku rasporeda unosi se zaposlenik čiji je raspored, datum rada te odabrana smjena. Zaposleniku je vidljiv samo njegov raspored. 

Entitet *Smjene*:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o smjeni | Id, Naziv, PocetnoVrijeme, ZavrsnoVrijeme, Poduzece | Unos od strane korisnika (voditelja odjela) | Forma za raspored smjena | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o smjeni. 

Format podataka: 
- Id – do 10 brojevnih znakova
- Naziv - do 255 znakova
- PocetnoVrijeme - time
- ZavrsnoVrijeme - time
- Poduzece - do 10 brojevnih znakova
<br/>

Entitet *Rasporedi_smjena*:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o rasporedu smjena | Korisnik, Datum, Smjena | Unos od strane korisnika (voditelja odjela) | Forma za raspored smjena | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o rasporedu smjena. 

Format podataka:
- Korisnik - do 10 brojevnih znakova
- Datum - date
- Smjena - do 10 brojevnih znakova
<br/>


#### 4.1.5. Pregled i rezervacija godišnjeg odmora i slobodnih dana (Iva Kozmač)
Funkcionalnosti pregleda i rezervacije godišnjeg odmora mogli bi pristupiti zaposlenici, voditelji i administrator. Zaposlenici bi imali mogućnost pregleda kalendara u kojemu su zapisani svi rani dani, te bi se mogli pribilježiti za dane godišnjeg odmora i potrebne slobodne dane. Voditelji odjela imali bi uvid u pribilježene dane, te bi iste mogli prihvatiti i odbiti. Administrator bi imao uvid u sve radnje koje se odvijaju u ovoj funkcionalnosti i mogućnost zabilježavanja za radne dane, ali on isto tako kao i voditelj, imao bi mogućnost prihvatiti svoj zahtjeva za slobodne dane. Nakon što se odobre zahtjevi zaposlenika, one bi ostale zabilježene na kalendaru i bile bi vidljive ostalim zaposlenicima.

##### Podatkovni tok
Prilikom odabira slobodnih dana/ godišnjeg odmora korisnici trebaju unesti zatražene podatke koje možemo vidjeti u ERA dijagramu u tablici Godisnji_odmori, te su korisnicima vidljivi podaci iz tablice Slobodni_dani u kojima je vidljivo koliko slobodnih dana imaju godišnje, koliko njih su iskoristili, te bi se automatski izračunavalo koliko im je slobodnih dana ostalo. 

Entitet *Godisnji_odmori*:

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci za zahtjev za slobodne dane. | Id, Korisnik, DatumOd, DatumDo, Odobrio, Odobreno | Unos od strane korisnika | Forma za odabir slobodnih dana | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o zatraženoj rezervaciji slobodnih dana

Format podataka: 
- Id – do 10 brojevnih znakova
- Korisnik – do 10 brojevnih znakova
- DatumOd – date
- DatumDo – date
- Odobrio – do 10 brojevnih znakova
- Odobreno – bool
<br/>

Entitet *Slobodni_dani*: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o slobodnim danima  | Id, Korisnik, SlobodniDani, IskoristeniDani | Unos od strane voditelja | Forma za pregled slobodnih dana | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o završenom pregledu 

Format podataka: 
- Id – do 10 brojevnih znakova
- Korisnik – do 10 brojevnih znakova
- SlobodniDani - do 10 brojevnih znakova
- IskoristeniDani - do 10 brojevnih znakova
<br/>


#### 4.1.6. Statistička obrada za unaprjeđenje poslovanja (Luka Kemenović)
Funkcionalnost statističke obrade podataka koristi podatke iz ostalih funkcionalnosti. Implementira obradu i grafički prikaz rezultata koristeći dostupne podatke iz određenog poduzeća. Unutar glavnog sučelja korisnik može birati period vremena za prikaz određene statistike, početno se pokazuje statistika za trenutni dan. Svakom promjenom datuma i pritiskom gumba osvježi mijenja se i prikaz statistike. Nakon unosa perioda vremena forma preko svoje .dll datoteke dohvaća potrebne podatke iz entiteta _Proizvodi_Na_Narudzbi_ i entiteta _Zapisnici_skladista_ i vrši operacije nad podacima o naručenim i izdanim proizvodima u obliku izvještaja. Primarno se implementacija fokusira na operaciji dobivanja omjera naručenih i izdanih proizvoda u nekom vremenskom intervalu koje odabere korisnik(naruceno / izdano). Ova funkcionalnost bi bila omogućena samo Administratoru.

##### Podatkovni tok

Za implementaciju nije potrebno kreirati entitete, pa stoga nije kreiran ni ERA dijagram.

Iz entiteta _Proizvodi_Na_Narudzbi_ koristi se količina prihvaćenih ponuda, a iz entiteta _Zapisnici_skladista_ provjerava se istintost atributa _Izdano_, te ako je narudžba izvršena uzimaju se podaci o isporučenim proizvodima.

Format podataka (primjer):

_Proizvodi_Na_Narudzbi_ => int

_Zapisnik skladišta_ => izdano - bit , _Kolicina_ => int

Prema tome ispisuje se rezultat omjera u grafičkom prikazu izvještaja. Također, postoji mogućnost izvoza u PDF obliku. 

#### 4.1.7. Vođenje evidencije materijala i gotovih proizvoda (Iva Kozmač)
Ova funkcionalnost je namijenjena kako bi se lakše zabilježio protok materijala i gotovih proizvoda u poduzeću. Na glavnoj formi nalazi se tablica sa popisom svih stavki koje su ušle ili izašle iz skladišta, a te stavke unosi zaposlenik (skladištar). Voditelji bi imali sve mogućnosti kao i zaposlenici, a administrator bi isto tako mogao vidjeti stavke koje su se unosile. 

##### Podatkovni tok
Za vođenje evidencije materijala/sirovina i gotovih proizvoda potrebno je povezati više tablica. Veze između više entiteta najbolje je pogledati preko ERA dijagrama. Sve potrebne podatke u pojedinim tablicama unose određeni korisnici, ovisno o njihovoj zaduženosti. 

Entitet *Zapisnici_skladista*
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o ulaznim/izlaznim stavkama skladišta | Id, Proizvod, Materijal, Kolicina, DatumVrijeme, Izdano, Zabiljezio | Unos od strane zaposlenika | Forma za zapis stanja skladišta | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o završenom unosu stavki

Format podataka: 
- Id - do 10 brojevnih znakova
- Proizvod - do 10 brojevnih znakova
- Materijal - do 10 brojevnih znakova
- Kolicina - do 10 brojevnih znakova
- DatumVrijeme - timestamp 
- Izdano - bit
- Zabiljezio - do 10 brojevnih znakova
<br/>

Iz entiteta *Materijali_i_sirovine*, kako bismo povukli materijal ili sirovinu koja nam je potrebna, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o materijalima i sirovinama | Id, Naziv, MjernaJednica, Kolicina, PoslovniPartner, Specifikacije, Poduzece | Unos od strane voditelja | Forma za pregled svih mjernih jedinica | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o materijalima i sirovinama

Format podataka: 
- Id - do 10 brojevnih znakova
- Naziv - do 255 znakova
- MjernaJedinica - do 10 brojevnih znakova
- Kolicina - do 10 brojevnih znakova
- PoslovniPartner - do 10 brojevnih znakova
- Specifikacije - do 255 znakova
- Poduzece - do 10 brojevnih znakova
<br/>

Iz entiteta *Proizvod*, kako bismo povukli proizvode, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o gotovim proizvodima | Id, Naziv, Specifikacije, Cijena, Poduzece | Unos od strane voditelja | Forma za pregled svih mjernih jedinica | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o gotovim proizvodima

Format podataka: 
- Id - do 10 brojevnih znakova
- Naziv - do 255 znakova
- Specifikacije - do 255 znakova
- Cijena - double
- Poduzece - do 10 brojevnih znakova
<br/>

Iz entiteta *Mjerne_jedinice*, kako bismo saznali mjernu jedinicu neke stavke, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o vrsti mjerne jedinice | Id, Naziv, Oznaka | Unos od strane voditelja | Forma za pregled svih mjernih jedinica | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o mjernim jedinicama

Format podataka: 
- Id - do 10 brojevnih znakova
- Naziv - do 255 znakova
- Oznaka - do 255 znakova
<br/>

Iz entiteta *Poslovni_partneri*, kako bismo znali koji koji proizvodi ili materijali pripadaju kojem partneru, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o parterima | Id, ImePoduzeca, OIB, ImeDirektora, PrezimeDirektora, KontaktBroj, Email, Adresa, Mjesto, Poduzece, VrstaPartnera, Poduzece | Unos od strane voditelja | Forma za pregled svih kupaca | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o partnerima

Format podataka: 
- Id - do 10 brojevnih znakova
- ImePoduzeca - do 255 znakova
- ImeDirektora - do 255 znakova
- PrezimeDirektora - do 255 znakova
- KontaktBroj - do 255 znakova
- Email - do 255 znakova
- Adresa - do 255 znakova
- Mjesto - do 10 brojevnih znakova
- Poduzece - do 10 brojevnih znakova
- VrstaPartnera - do 255 znakova
- Poduzece - do 10 brojevnih znakova
<br/>

Iz entiteta *Vrste_partnera*, kako bismo znali koji vrste partnera imamo, preuzimamo: 

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o vrsti partnera | Id, Naziv | Unos od strane voditelja | Forma za pregled svih kupaca | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o vrsti partnera

Format podataka: 
- Id - do 10 brojevnih znakova
- Naziv - do 255 znakova
<br/>


#### 4.1.8.Generalne obavijesti i novosti (Luka Kemenović)
Funkcionalnost generalnih obavijesti je zamišljena kao potpora u komunikaciji unutar jednog poduzeća. Glavno sučelje bi omogućavalo korisniku vidjeti sve njemu dostupne objavljene obavijesti, odabirom na određenu obavijest otvarala bi se zasebna forma sa prikazom 
svih komentara za određenu obavijest. Nakon prikaza komentara korisnik bi svojevoljno mogao dodati i novi komentar na određenu obavijest. Voditelji odjela i administrator bi mogli kreirati, brisati i uređivati obavijesti, te se njima početkom prikaza obavijesti kreira drukčije sučelje.

##### Podatkovni tok
Za implementaciju obavijesti i novosti potrebno je povezati dva entiteta, obavijest i njezine komentare. Veze između više entiteta najbolje je proučiti preko ERA dijagrama. Potrebne podatke u entitetima unose određeni korisnici, međutim neke se postavljaju same.

Zato u entitetu _Obavijest_ imamo sljedeće podatke:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o obavijesti | Id, Naslov, Autor, Sadržaj, Datum i vrijeme , Poduzece | Unos od strane administratora, voditelja odjela ili se podaci popunjuju automatski | Forma za unos obavijesti | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o kreiranoj obavijesti

Format podataka:
- Id - do 10 brojevnih znakova
- Naslov - do 510 znakova
- Autor - do 10 brojevnih znakova
- Sadržaj- do 1020 znakova
- Datum i vrijeme - datetime
- Poduzece - do 10 brojevnih znakova

Odabirom obavijesti prikazali bi sve dodijeljene komentare i otvarali novu formu za unos komentara. Kako bi smo svakoj obavijesti dodijelili svoje komentare koristimo entitet _Komentar_:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o komentaru | Id, Autor komentara, Sadržaj komentara, Datum i vrijeme, id_obavijest | Unos od strane korisnika ili se podaci popunjavaju automatski | Forma za unos komentara | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o kreiranom komentaru

Format podataka:
- Id - do 10 brojevnih znakova
- Autor komentara - do 255 znakova
- Sadržaj komentara - do 255 znakova
- Datum i vrijeme - datetime
- id_obavijest - vanjski ključ na entitet _Obavijest_ (do 10 brojevnih znakova)

#### 4.1.9. Zaprimanje narudžbe i kreiranje ponude - prodaja (Helena Potočki)
Ovu funkcionalnost nazivamo Prodaja jer vrši sve radnje koje su potrebne u procesu prodaje. Prodajna funkcija unosi u sustav proizvode koje poduzeće proizvodi. Proizvode unosi voditelj odjela. Prilikom primanja narudžbe, zaposlenik u prodaji kreira narudžbu te nakon toga kreira Ponudu koju šalje kupcu. Ako kupac ne prihvati ponudu, zaposlenik u Prodaji mijenja Ponudu po dogovoru s kupcem te ponovno šalje kupcu. Kada je Ponuda prihvaćena, zaposlenik u Prodaji kreira radni nalog prema ponudi. U radni nalog se također zapisuju materijali i sirovine potrebni za proizvodnju proizvoda. Zaposlenici imaju pristup podacima o proizvodima, no ne mogu ih dodavati, mijenjati ni brisati. Podatke o proizvodima, narudžbama, ponudama i radnim nalozima zaposlenici mogu dodavati, mijenjati i brisati. Voditelj odjela i administrator imaju pristup svim podacima (proizvodi, narudžbe, ponude i radni nalozi) te ih mogu dodavati, mijenjati i brisati.  

##### Podatkovni tok
Za implementaciju cjelokupne funkcionalnosti Prodaje potrebno je imati sljedeće entitete: Proizvodi, Narudzbe, Ponude, RadniNalozi te pomoćni entiteti Proizvodi_na_narudzbi, Proizvodi_na_ponudi, Materijali_na_nalogu. Pomoćni entiteti nam služe za povezivanje entiteta vezom „više na više“. 

Entitet *Proizvodi*:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o proizvodu | Id, Naziv, Specifikacije, Cijena, Poduzece | Unos od strane korisnika (voditelja odjela) | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o proizvodu

Format podataka: 
- Id - do 10 brojevnih znakova
- Naziv - do 255 znakova
- Specifikacija - do 255 znakova
- Cijena - do 10 znakova (decimalni broj)
- Poduzece - do 10 znakova
<br/>

Entitet *Narudzbe*:

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o narudžbi | Id, Kupac, Datum, Napomena, Poduzece | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o narudžbi. 

Format podataka:
- Id - do 10 brojevnih znakova
- Kupac - do 10 brojevnih znakova
- Datum - date
- Napomena - do 255 znakova
- Poduzece - do 10 brojevnih znakova
<br/>

Entitet *Proizvodi_na_narudzbi* je pomoćni entitet za spajanje proizvoda i narudžbe. Služi nam za spremanje podataka o tome koji se proizvodi nalaze na narudžbi. 


Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o proizvodima na narudžbi | Proizvod, Narudzba, Kolicina | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o proizvodima na narudžbi. 

Format podataka:
- Proizvod - do 10 brojevnih znakova
- Narudzba - do 10 brojevnih znakova
- Kolicina - do 10 brojevnih znakova
<br/>

Entitet *Ponude*:

Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o ponudi | Id, Narudzba, Korisnik | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o ponudi. 

Format podataka:
- Id - do 10 brojevnih znakova
- Narudzba - do 10 brojevnih znakova
- Korisnik - do 10 brojevnih znakova
<br/>

Entitet *Proizvodi_na_ponudi* je pomoćni entitet za spajanje proizvoda i ponude. Služi nam za spremanje podataka o tome koji se proizvodi nalaze na ponudi. Ti podaci unose se prilikom kreiranja ponude prema narudžbi za što se ne može koristiti entitet *Proizvodi_na_narudžbi* zbog toga što se ponuda ne kreira nužno prema narudžbi nego postoje promjene, ovisno o situaciji.  


Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o proizvodima na ponudi | Proizvod, Ponuda, Kolicina, JedinicnaCijena | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o proizvodima na ponudi. 

Format podataka:
- Proizvod - do 10 brojevnih znakova
- Ponuda - do 10 brojevnih znakova
- Kolicina - do 10 brojevnih znakova
- JedinicnaCijena - do 10 brojevnih znakova (decimalni broj)
<br/>

Entitet *Radni_nalozi*:
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o radnom nalogu | Id, Zaposlenik, DatumIzdavanja, DatumIzvrsenja, Ponuda | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o radnom nalogu. 

Format podataka:
- Id - do 10 brojevnih znakova
- Korisnik - do 10 brojevnih znakova
- DatumIzdavanja - date
- DatumIzvrsenja - date
- Ponuda - do 10 brojevnih znakova
<br/>

Entitet *Materijali_na_nalogu* je pomoćni entitet za spajanje radnog naloga i materijala koji se na njemu nalazi. Ovaj entitet služi kao spremište podataka o materijalima i sirovinama koje zaposlenik unese prema proizvodima na ponudi koje je potrebno proizvesti. 
Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka
----- | ---- | ----- | --------- | ------ | --------------- | --------------
Podaci o materijalu ili sirovini na radnom nalogu | RadniNalog, Materijal, Kolicina | Unos od strane korisnika | Forma za prodaju | Svi alfanumerički znakovi | Broj znakova | Povratna poruka o materijalima i sirovinama na radnom nalogu. 

Format podataka:
- RadniNalog - do 10 brojevnih znakova
- Materijal - do 10 brojevnih znakova
- Kolicina - do 10 brojevnih znakova
<br/>


#### 4.2 Nefunkcionalni zahtjevi 
Nefunkcionalni zahtjevi služe kako bi se funkcionalni zahtjevi mogli što lakše izvoditi i biti što pristupačniji.
 - Jednostavno korištenje – aplikacija sadrži intuitivno kretanje te nije potrebno dodatno učenje kako bi se mogla koristiti
 - Dizajn – dizajn je ugodan za korištenje, bez nepotrebnih dodataka
 - Skalabilnost – aplikacija će moći raditi sa malim vremenskim zaostatkom, neovisno o broju dodanih poduzeća i korisnika
 - Optimiziranost - aplikacija će izvršavati sve zahtjeve klijenata na ispravan i učinkovit način

<br/>

## 5. Izgled
U ovome poglavlju prikazan je početni dizajn aplikacije Honingion, te podaci o korištenim dizajnerskim elementima. 
<br/>

Korištene boje: 
Naziv | RGB | HEX
----- | --- | ---
**Crna** | 0, 0, 0 | #000000
**Bijela** | 255, 255, 255 | #ffffff
**WhiteSmoke** | 245, 245, 245 | #f5f5f5
**Svijetlo-siva #1** | 230, 230, 230 | #e6e6e6
**Gray** | 128, 128, 128 | #808080
**Svijetlo-crvena** | 252, 83, 71 | #fc5347

Korišten font: 
- **Segoe UI** *(sve varijacije)*

<br/>

[![Login forma](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Login%20forma.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Login%20forma.png)

*Slika 3. Forma za prijavu*

<br/>

[![Home forma](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Home%20forma%20-%20frame.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Home%20forma%20-%20frame.png)

*Slika 4. Početna forma*