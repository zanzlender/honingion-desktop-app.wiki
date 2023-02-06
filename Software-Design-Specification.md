## 1. Uvod

### 1.1. Svrha
Software design specification jest dokument čija je svrha detaljno opisati arhitekturu, dizajn i logiku programskog dizajna aplikacije Honingion za poduzeće HON-ING d.o.o. Aplikacija će služiti dotičnom poduzeću kao interna aplikacija pomoću koje će korisnici moći olakšano obavljati svakodnevne zadatke, pratiti svoj rad te olakšati određene procese unutar poduzeća. Ovaj dokument prikazati će i objasniti sve funkcionalne i nefunkcionalne zahtjeve poduzeća HON-ING d.o.o. Također, detaljno će biti objašnjena komunikacija unutar samog sustava, kako bi se čitatelju pružio uvid u definiciju i dizajn samog sustava.

### 1.2. Opseg
Software design specification (u nastavku: SDS) dokument pružiti će uvid u logičko rješenje za sve funkcionalne i nefunkcionalne zahtjeve kao što je opisano u Software requirements specification (u nastavku: SRS) dokumentu. Opisuju se: okviri sustava, arhitektura, komponente, baze podataka, biblioteke trećih strana te korišteni algoritmi. 

### 1.3 Namijenjeni čitatelji
- Upravno tijelo poduzeća HON-ING d.o.o.
- Mentor projekta
- Nastavnici kolegija Programsko inženjerstvo na Fakultetu Organizacije i Informatike u Varaždinu
- Studenti kolegija Programsko inženjerstvo na Fakultetu Organizacije i Informatike u Varaždinu

## 2. Arhitektura

### 2.1. Komponente i grafička sučelja
#### 2.1.1. Komponente
- Korisnik (zaposlenik - radnik)

Korisnik je jedna od četiriju najbitnijih komponenti ovog sustava. Korisnik predstavlja jednu od uloga unutar sustava i biti će korištena od strane svih zaposlenika-radnika unutar poduzeća. Ovisno o odjelu kojemu su dodijeljeni moći će pristupati funkcionalnostima koje će im olakšati svakodnevni rad. Dodatno, svaki korisnik moći će pregledavati novosti i obavijesti o cijelom poduzeću, pregledavati smjene rada, pregledavati i rezervirati godišnje odmore i dr.

- Voditelj (zaposlenik – voditelj odjela)

Voditelj odjela imati će sve mogućnosti koje ima i Korisnik. Dodatno, kako je svaki voditelj zadužen za određeni odjel, imati će pregled nad svim zaposlenicima svog odjela, moći će slati obavijesti cijelom poduzeću, te će biti zadužen za pregledavanje i odobravanje rezervacija godišnjih odmora od strane zaposlenika svog odjela. Prikaz sučelja biti će identičan onom od zaposlenika, uz razliku da će biti prikazane gumbovi i sučelja povezanim uz spomenute funkcionalnosti.

- Administrator (zaposlenik - poslovođa)

Administratori poduzeća jesu upravno tijelo poduzeća, te opcionalno osobe zadužene od strane upravnog tijela. Glavna zadaća administratora jest upravljanje poduzećem i administriranje drugih korisnika. Imati će pregled nad svim funkcionalnostima *Korisnika* i * Voditelja*, uz dodatan pregled svih zaposlenika i svih odjela poduzeća te uređivanja istih. 

- Superadministrator

Superadministrator jest bazna komponenta ovog sustava, iz razloga što jedino on ima pravo dodavati nova poduzeća u sustav. Glavna uloga, uz dodavanje poduzeća, jest dodavanje početnih administratora u bazu podataka kako bi oni mogli kasnije upravljati svojim poduzećem.

- Autentifikacija
Komponenta autentifikacije bitna je za ispravno korištenje sustava iz više razloga. Omogućuje prijavu korisnikau sustav, proslijeđuje prijavljenog korisnika u sustav, a sve to radi na siguran način kako bi onemogučila zlouporabu.


#### 2.1.2. Grafička sučelja
Grafička sučelja podijeljenja su prema komponentama, svaka naredna komponenta sadrži sve što i prethodne. Izuzetak jest Superadministrator komponenta, stoga će biti navedena sva sučelja koja se koristi unutar nje.
<br>

##### Autentifikacija

- **PrijavaForm**: Ovo sučelje jest prvo sučelje koje se otvara svim korisnicima ove aplikacije. Unose se podaci i ako su ispravno, korisnik se prijavljuje u sustav i proslijeđuje se na početni zaslon, ovisno o njegovoj ulozi. 


##### Korisnik

- **NovostiObavijestiForm**: Ovo je sučelje koje se prvo otvara nakon uspješne prijave korisnika. Ono će prikazivati sve novosti i obavijesti unutar poduzeća.

- **RasporedForm**: U ovom sučelju prikazuje se kalendar sa svim unesenim smjenama za korisnika. Korisnik ne vidi smjene drugih korisnika te ne može dodavati ni brisati raspored smjena, već može samo čitati.  

- **GodisnjiOdmorForm**: U ovom sučelju prikazuje se kalendar sa svim slobodnim danima u godini te rezervirani godišnji odmori. Dodatno, korisniku se prikazuje broj iskorištenih i preostalih slobodnih dana u godini.

- **RezervirajGodisnjiOdmorForm**: Ovom sučelju se pristupa sa sučelja *GodisnjiOdmorForm* klikom na gumb *Rezerviraj godišnji*. Korisnik može odabrati od kada i do kada bi želio biti na godišnjem odmoru, te isti rezervirati.

- **ProdajaForm**: Ovo sučelje je omogućeno svim korisnicima koji su zaposleni u odjelu Prodaje. Na ovoj formi je izbornik preko kojeg se može pristupiti narudžbama, ponudama, radnim nalozima te se na formi nalazi i lista proizvoda koje poduzeće proizvodi. 

- **NarudzbaForm**: Ovo sučelje služi za prikaz svih narudžbi. Također, preko ovog sučelja možemo pristupiti formi za dodavanje narudžba. Ovom sučelju pristupa se preko forme *ProdajaForm*.

- **DodajNarudzbuForm**: Ovo sučelje služi za dodavanje narudžbi. Pristupa mu se preko *NarudzbaForm*.

- **PonudaForm**: Ovo sučelje služi za prikaz svih ponuda te preko njega pristupamo sučelju za dodavanje ponuda. Ovom sučelju pristupa se preko *ProdajaForm*.

- **DodajPonuduForm**: Ovo sučelje služi za dodavanje ponuda. Pristupa mu se preko *PonudaForm*.

- **RadniNalogForm**: Ovo sučelje služi za prikaz svih radnih naloga te preko njega pristupamo sučelju za dodavanje radnih naloga. Ovom sučelju pristupa se preko *ProdajaForm*. 

- **DodajNalogForm**: Ovo sučelje služi za dodavanje radnih naloga. Pristupa mu se preko *RadniNalogForm*.

-**IzmijeniNalogForm**: Ovo sučelje služi za izmjenu radnih naloga. Pristupa mu se preko *RadniNalogForm*.


- **SkladisteForm**: Ovo sučelje je omogućeno svim korisnicima koji su u odjelu Skladišta. Korisnici imaju pregled nad svim materijalima i sirovinama unutar poduzeća.

- **ZapisnikSkladistaForm**: Ovom sučelju se pristupa preko *SkladisteForm* i služi kako bi se vidjele sve ulazne i izlazne stavke skladišta. 

- **DodajNovuStavkuSkladistaForm**: Ovom sučelju se pristupa sa sučelja *ZapisnikSkladistaForm*. Upisivanjem potrebnih podataka omogućuje se dodavanje novog materijala, sirovine ili gotovog proizvoda u bazu podataka.

- **IzmijeniStavkuSkladistaForm**: Ovom sučelju se pristupa sa sučelja *ZapisnikSkladistaForm*. Prikazuju se podaci traženog materijala, sirovine ili gotovog proizvoda i omogućuje izmjena istih.

- **DodajProizvod**: Ovom sučelju pristupa se preko sučelja *ProdajaForm*. Upisivanjem podataka omogućuje se dodavanje novog proizvoda u bazu podataka. 


##### Voditelj

- **MojOdjelForm**: Ovim sučeljem prikazuju se svi podaci o odjelu za koji je određeni voditelj zadužen. Prikazuju se svi zaposlenici unutar odjela. 

-**IzmijeniProizvodForm**: Ovo sučelje služi za izmjenu proizvoda. Pristupa mu se preko *ProdajaForm*.

- **DodajObavijestForm**: Ovom sučelju se pristupa sa sučelja *NovostiObavijestiForm*. Omogućuje se dodavanje nove obavijesti za cijelo poduzeće upisivanjem ispravnih podataka.

- **DodajMaterijalForm**: Ovom sučelju se pristupa preko *SkladisteForm* i služi za dodavanje nove stavke materijala i sirovina.

- **PoslovniPartnerForm**: Ovom sučelju pristupa se preko *HomeForm* i služi za pregled svih poslovnih partnera poduzeća.

- **DodajPoslovnogParneraForm**: Ovom sučelju pristupa se preko sučelja *PoslovniPartnerForm* i služi za dodavanje novih poslovnih partnera poduzeća.

- **DodajSmjenuForm**: Ovom sučelju pristupa se preko sučelja *RasporedForm* i služi za dodavanje smjena. 

- **IzmijeniSmjenuForm**: Ovom sučelju pristupa se sa sučelja *PregledSmjenaForm*. Otvara se forma sa podacima smjene koju smo prethodno selektirali i moguće je izmijeniti njene podatke.

- **DodajRasporedForm**: Ovom sučelju pristupa se preko sučelja *RasporedForm* i služi za dodavanje rasporeda. 


##### Administrator

- **StatistikaForm**: Ovo sučelje prikazuje statistiku cijelog poduzeća administratoru nakon odabira vremenskog perioda za koji želi vidjeti statistiku.

- **DodajObavijestForm**: Ovom sučelju se pristupa sa sučelja *NovostiObavijestiForm*. Omogućuje se dodavanje nove obavijesti za cijelo poduzeće upisivanjem ispravnih podataka.

- **BazaZaposlenikaForm**: Ovim sučeljem omogućuje se administrator pregled nad svim zaposlenicima unutar poduzeća i njihovim podacima. Korisnike je moguće dodavati, mijenjati i/ili brisati.

- **DodajZaposlenikaForm**: Ovom sučelju pristupa se sa sučelja *BazaZaposlenikaForm*. Otvara se forma sa podacima zaposlenika i moguće je dodati novog zaposlenika u bazu podataka.

- **IzmijeniZaposlenikaForm**: Ovom sučelju pristupa se sa sučelja *BazaZaposlenikaForm*. Otvara se forma sa podacima zaposlenika kojeg smo prethodno selektirali i moguće je izmijeniti podatke zaposlenika.

- **PregledOdjelaForm**: Ovo sučelje prikazuje tablicu sa svim odjelima unutar poduzeća i zaposlenika unutar tog odjela. Omogućeno je dodavanje zaposlenika u odjel.

- **DodajOdjelForm**: Ovom sučelju pristupa se sa sučelja *PregledOdjelaForm*. Otvara se forma sa podacima odjela i moguće je dodati novog zaposlenika u bazu podataka.

- **IzmijeniOdjelForm**: Ovom sučelju pristupa se sa sučelja *PregledOdjelaForm*. Otvara se forma sa podacima odjela kojeg smo prethodno selektirali i moguće je izmijeniti njegove podatke.


##### Superadministrator

- **SvaPoduzecaForm**: Ovo sučelje je prvo sučelje koje se otvara prilikom uspješne prijave superadministratora. Tablično su prikazana sva poduzeća koji su korisnici ovog sustava. Moguće je dodavanje, izmjena i/ili brisanje istih.

- **DodajPoduzeceForm**:  Ovom sučelju pristupa se sa sučelja *PregledSmjenaForm*. Otvara se forma sa podacima poduzeca i moguće je dodati novo poduzece u bazu podataka.

- **IzmijeniPoduzeceForm**: Ovom sučelju pristupa se sa sučelja *PregledSmjenaForm*. Otvara se forma sa podacima poduzeca koje smo prethodno selektirali i moguće je izmijeniti njegove podatke.

- **BazaZaposlenikaForm**: Funkcionalnost je jednaka kao kod Administratora, razlika je u tome što ovo sučelje prikazuje sve zaposlenike svih poduzeća.

- **DodajZaposlenikaForm**: Ovom sučelju pristupa se sa sučelja *BazaZaposlenikaForm*. Otvara se forma sa podacima zaposlenika i moguće je dodati novog zaposlenika u bazu podataka. Superadministrator mora dodati minimalno jednog administratora za novo kreirano poduzeće.

- **IzmijeniZaposlenikaForm**: Ovom sučelju pristupa se sa sučelja *BazaZaposlenikaForm*. Otvara se forma sa podacima zaposlenika kojeg smo prethodno selektirali i moguće je izmijeniti podatke zaposlenika.


### 2.2. Arhitektura sustava
<br>

[![Arhitektura sustava Honingion](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Arhitektura.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Arhitektura.png)

*Slika 1. Arhitektura sustava Honingion*
<br>

Središnji element sustava Honingion jest stolna aplikacija koju će koristiti svi zaposlenici poduzeća i superadministrator. Preko stolne aplikacije svaki od sudionika može pristupiti funkcionalnostima ovog sustava. Ovdje valja napomenuti kako je aplikaciju moguće instalirati na poslovnim i privatnim računalima, tako će korisnici uvijek moći pristupati svojim podacima. Prilikom izvršavanja bilo koje funkcionalnosti koja treba čitati, upisati, mijenjati ili brisati neke podatke iz baze podataka, šalje se upit, a baza odgovara porukom o uspješnosti, odnosno neuspješnosti zadanog upita. Primjerice, prilikom prijavljivanja korisnika provjerava se da li uneseni podaci odgovaraju onima u bazi, tj. šalje se upit bazi podataka za korisnika sa traženom e-mail adresom.  

## 3. Baza podataka
Kako bismo mogli kreirati bazu podataka, bilo je potrebno prvo analizirati sve funkcionalne zahtjeve u kontekstu poduzeća HON-ING d.o.o., što uključuje analizu poslovnog aspekta poduzeća. Utvrđeno je da svako poduzeće ima zaposlenike, odnosno Korisnike aplikacije, koji su definirani imenom, prezimenom, OIB-om, adresom, e-mail adresom, prebivalištem i kontakt brojem. Dodatno svaki korisnik ima jednu od četiri definirane uloge (korisnik, voditelj, administrator, superadmnistrator). Unutar poduzeća zaposlenici i voditelji su dodijeljeni odjelima, stoga je i odjel jedan od definirajućih atributa korisnika. Svaki korisnik mora imati vlastitu lozinku kojom će se moći prijavljivati u sustav, koja je zbog sigurnosnih razloga smještena u zasebnu tablicu. Jedna od funkcionalnosti jest prikaz novosti i obavijesti, sukladno tome potrebno je kreirati entitet za spremanje obavijesti i komentara. Svaka obavijest i komentar treba sadržavati autora, sadržaj, datum i vrijeme objave, dodatno svaka obavijest treba imati zadan naslov. Kako korisnici mogu pregledavati i rezervirati godišnji odmor i slobodne dane potrebno je oboje spremati kako bi mogli imati pregled svih zaposlenika. Korisnici mogu izabrati od kada i do kada bi željeli rezervirati godišnji odmor, ovisno o broju slobodnih dana koji su im preostali, sukladnu Zakonu o radu. Poduzeće redovito posluje se poslovnim partnerima, pod čime se podrazumijevaju klijenti i dobavljači. Kako su poslovni partneri bitna stavka u poslovanju poduzeća, valja spremiti sve podatke koji su bitni za ispravnu suradnju između poduzeća, što uključuje: naziv poduzeća, ime i prezime direktora, OIB poduzeća, kontakt broj i e-mail adresa te stvarna adresa poduzeća. Unutar odjela prodaje, zaposlenici u razgovoru sa klijentima zapisuju narudžbe sa svim stavkama, proizvodima, koje klijent želi izraditi. Temeljem narudžbe kreira se ponuda koja sadrži sve podatke o klijentu i proizvodima koji se trebaju izraditi. Proizvodi su definirani nazivom, cijenom i posebnim specifikacijama. Nakon što je ponuda prihvaćena od strane kupca, zaposlenik u Prodaji kreira radni nalog prema ponudi. Iz jedne ponude može se kreirati više radnih naloga, ovisno o vrstama proizvoda koje treba proizvesti. Također, zaposlenik u prodaji na radni nalog bilježi materijale i sirovine koji su potrebni za proizvodnju proizvoda. Pritom je neophodan odjel skladišta, koji je zadužen za sve otpreme i dopreme materijala, sirovina i gotovih proizvoda. Sukladno tome, svaki zaposlenik u skladištu mora imati pregled nad spomenutim. Finalno, kako je namjena ovog sustava da bude skalabilan i omogućuje korištenje od strane više poduzeća, potrebno je kreirati popis poduzeća korisnika. 
<br>

Iz navedenog opisa sustava izrađen je sljedeći ERA model:
<br>

[![ERA model](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/ERA.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/ERA.jpg)

*Slika 2. ERA model*

## 4. Funkcionalni i nefunkcionalni zahtjevi
U ovome poglavlju biti će detaljno pojašnjeni svi funkcionalni i nefunkcionalni zahtjevi od strane klijenta. Uz opis pojedine funkcionalnosti biti će objašnjeno kako će se logički i programski izvršiti funkcionalnosti te koji su sve podaci potrebni prilikom stvaranje iste.

### 4.1. Funkcionalni zahtjevi

#### 4.1.1. Prijava u sustav (Zan Zlender)
Sučelje za prijavu prvo se pojavljuje nakon pokretanja aplikacije, neovisno o ulozi korisnika. Korisnik tada unosi e-mail adresu i lozinku u odgovarajuće tekstualne okvire i mora kliknuti na gumb **Prijavi se** kako bi se mogao prijaviti u sustav. Nakon pritiska na gumb obavlja se provjera u bazi podataka. U slučaju da su podaci ispravni provjerava se uloga korisnika te mu se sukladno ulozi otvara odgovarajuće sučelje. U suprotnom, ispisuje se poruka *Uneseni podaci nisu ispravni* i zahtjeva se ponovni unos.
<br/>

Iz navedenog opisa i ERA dijagrama na [Slici 2. iz poglavlja *3. Baza podataka*](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/wiki/Software-Design-Specification#3-Baza-podataka) kreirali smo programsko rješenje dijagram klasa potrebnih za funkcionalnost prijave u sustav, prikazano na slici 3.
<br/>

[![Dijagram klasa - prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20klasa.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20klasa.jpg)

*Slika 3. Dijagram klasa – prijava*

<br/>

##### Scenarij prijave u sustav
  1. Korisnik pokreće aplikaciju
  2. Sustav pokreče sučelje za prijavu
  3. Korisnik unosi prijavne podatke i klika na gumb Prijavi se
  4. Sustav provjerava ispravnost unesenih podataka u bazi podataka, pomoću bibilioteke *Autentifikacija.dll*
  5. Sustav pokreće glavno sučelje ovisno o ulozi korisnika

##### Iznimke:
* 3.a Ukoliko korisnik ne unese ispravan format e-mail adrese sustav prikazuje grešku.
* 4.a Ukoliko e-mail adresa nije pronađena ili lozinka nije ispravna sustav prikazuje grešku.

<br/>

Na sljedećoj slici možete vidjeti dijagram slijeda za navedeni scenarij, koji opisuje kako se process prijave odvija unutar sustava. Vidljivo je kako se vrši komunikacija među elementima sustava. Konkretno su to **forma za prijavu**, gdje korisnik unosi svoje podatke, **biblioteka Autentifikacija.dll**, koja validira unos korisnika na strani servera, **baza podataka** i **početna forma**.


[![Dijagram slijeda - prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20slijeda.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20slijeda.jpg)

*Slika 4. Dijagram slijeda – prijava*

<br/>

Veliku ulogu u cjelokupnom procesu prijave ima biblioteka **Autentifikacija.dll**. Iz prethodnih dijagrama i opisa možemo zaključiti kako prilikom klika korisnika na gumb Prijavi se, sustav uspostavlja vezu sa bazom podataka preko biblioteke kako bi mogao validirati unos. Uspješnošću validacije provjerava se uloga Korisnika te ovisno o istoj, sustav pokreće odgovarajući početni zaslon. Logiku spomenute implementacije možete vidjeti na dijagramu aktivnosti na slici 5. 


[![Dijagram aktivnosti - prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20aktivnosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Prijavljivanje%20-%20Dijagram%20aktivnosti.jpg)

*Slika 5. Dijagram aktivnosti - prijava*

<br/>

##### Tok podataka
U procesu prijave koriste se tablice *Korisnici* i *Korisnicki_racuni* kako bi se provjerilo da li korisnik sa unešenom Email adresom uopće postoji te da li se unešena lozinka podudara sa onom u bazi podataka. Ipak kako bismo znali koji je korisnik zapravo prijavljen radi ispravnosti i povezanosti sa drugim formama, potrebno je proslijediti samog korisnika i njegovu ulogu. Kako bismo dopunili object Korisnika sa svim potrebnim podacima koje sadrži, trebamo još koristiti tablice *Vrste_korisnika*, *Gradovi*, *Poduzeca*, *Odjel*. Ispravnost podataka je najbitnija u ovom procesu jer u suprotnom slučaju korisnik uopće ne može krenuti koristiti aplikaciju. Logika toka podataka u ovom procesu opisana je dijagramom toka podataka na slici 6.

[![Dijagram toka podataka - prijava](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Dijagram%20tokova%20podataka%20-%20prijava.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Dijagram%20tokova%20podataka%20-%20prijava.png)

*Slika 6. Dijagram toka podataka – prijava*

<br/>


#### 4.1.2. Administracija korisnika (Zan Zlender)
Funkcija administriranja korisnika namijenjena je korisnicima sa ulogom administratora ili superadministratora. Omogućuje pregledavanje, dodavanje, ažuriranje i brisanje korisnika iz baze podataka. Razlika u spomenutim ulogama jest da superadministrator ima pregled nad svim korisnicima svih poduzeća i može proizvoljno mijenjati sve, dok administrator to isto može samo za poduzeće kojem je dodijeljen. Dodatno, sam administrator ima mogućnost upravljanja svim funkcionalnostima poduzeća. U mogućnosti je dodavati, uređivati i brisati sve obavijesti unutar poduzeća, također ima pregled nad svim zahtjevima za godišnje odmore te iste može odobravati, odnosno odbijati. Pomoću popisa svih odjela unutar poduzeća, administrator ima jednostavan pregled nad poduzećem te iste može proizvoljno mijenjati, dodavati ili brisati. Specifično za administratora jest funkcija statistike, analizom podataka u bazi stvara se pregledan i koristan grafički prikaz koji upravnom tijelu poduzeća omogućava bolje upravljanje i otvara mogućnost pronalaska prostora za poboljšanje poslovanja. Odjeli prodaje i skladišta imaju vlastite funkcionalnosti koje im mogu olakšati rad, administrator ima pregled nad svima. Jedna funkcionalnost koja je srodna administratoru i superadministratoru jest upravljanje ulogama. Ovaj funkcionalnost malo je solženija zato što koristi sve ostale funkcionalnosti aplikacije, stoga će i programska logika biti nešto složenija. Za lakše razumijevanje samih funkcionalnosti razmotrite dijagram slučajeva korištenja na slici 7.


[![Dijagram slučaja korištenja - Administriranje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Use%20case.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Use%20case.jpg)

*Slika 7. Dijagram slučajeva korištenja – administriranje*

<br/>

Iz navedenog opisa i ERA dijagrama na Slici 2. iz poglavlja *3. Baza podataka* kreirali smo programsko rješenje dijagrame klasa potrebnih za funkcionalnost administriranja koji je prikazan na slici 8.


[![Dijagram klasa - administriranje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Class%20diagram.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Class%20diagram.jpg)

*Slika 8. Dijagram klasa – administriranje*

<br/>

##### Scenarij dodavanja zaposlenika
  1. Korisnik klika na gumb Dodaj zaposlenika
  2. Sustav prikazuje formu za unos zaposlenika
  3. Korisnik unosi podatke
  4. Korisnik klika gumb Dodaj
  5. Unosi se novi korisnik u bazu
##### Iznimke
- 3.a Ako korisnik unese neki netekstualni znak u tekstualno polje Ime ili Prezime onemogućen je gumb za dodavanje.
- 3.b Ako korisnik ne unese ispravan format email adrese u tekstualno polje Email onemogućen je gumb za dodavanje.
- 3.c Ako korisnik unese nebrojevni znak u polje OIB ili znakovni niz nema točno 11 znakova onemogućen je gumb za dodavanje.
- 3.d Ako korisnik ne unese sve podatke, osim odjela, onemogućen je gumb za dodavanje.
- 4.a Ako je korisnik unio podatke koji stvaraju konflikt sa podacima u bazi, konkretno atributima OIB i e-mail, sustav javlja grešku.

<br/>

##### Scenarij izmjene zaposlenika
  1. Korisnik klika na neki popunjeni redak u tablici zaposlenika
  2. Korisnik klika na gumb izmijeni
  3. Otvara se sučelje za izmjenu korisnika sa popunjenim podacima odabranog zaposlenika
  4. Korisnik proizvoljno mijenja podatke
  5. Korisnik klika na gumb spremi
  6. Ažurira se zaposlenik u bazi
##### Iznimke
- 2.a Ako korisnik nije odabrao nijednog zaposlenika iz tablice onemogućen je gumb za izmjenu.
- 4.a Ako korisnik unese neki netekstualni znak u tekstualno polje Ime ili Prezime onemogućen je gumb za dodavanje.
- 4.b Ako korisnik ne unese ispravan format email adrese u tekstualno polje Email onemogućen je gumb za dodavanje.
- 4.c Ako korisnik unese nebrojevni znak u polje OIB ili znakovni niz nema točno 11 znakova onemogućen je gumb za dodavanje.
- 4.d Ako korisnik ne unese sve podatke, osim odjela, onemogućen je gumb za spremanje.
- 5.a Ako je korisnik unio podatke koji stvaraju konflikt sa podacima u bazi, konkretno atributima OIB i e-mail, sustav javlja grešku.

<br/>

##### Scenarij brisanja zaposlenika
  1. Korisnik klika na neki popunjeni redak u tablici zaposlenika
  2. Korisnik klika na gumb Obriši
  3. Sustav zahtjeva potvrdu prije brisanja
  4. Korisnik klika na gumb Potvrdi
  5. Sustav briše zaposlenika iz baze
##### Iznimke
- 2.a Ako korisnik nije odabrao nijednog zaposlenika iz tablice onemogućen je gumb za izmjenu.

<br/>

U ovome procesu postoji mnogo slučajeva, kao što je prethodno opisano. Kako bi se jednostavnije mogli snaći u nastavku su prikazani dijagrami aktivnosti, koji prikazuju programsku logiku kojom će ova funkcionalnost biti ostvarena. Dodavanje korisnika kao što je opisano u *Scenariju dodavanja korisnika* vrši se unutar sučelja za dodavanje zaposlenika.


[![Dijagram aktivnosti - dodavanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20dodavanje%20korisnika%20-%20Dijagram%20aktivnosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20dodavanje%20korisnika%20-%20Dijagram%20aktivnosti.jpg)

*Slika 9. Dijagram aktivnosti - dodavanje korisnika*

<br/>


U odnosu na dodavanje zaposlenika, izmjena je veoma slična. Jedina razlika jest da korisnik mora odabrati zaposlenika iz tablice kojeg želi izmijeniti. Forma koja se otvara identična je onoj za dodavanje, sa razlikom da se u ovom scenariju popunjavaju tekstualni okviri sa podacima odabranog zaposlenika.  

[![Dijagram aktivnosti - izmjena korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20izmjena%20zaposlenika%20-%20Dijagram%20aktivnosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20izmjena%20zaposlenika%20-%20Dijagram%20aktivnosti.jpg)

*Slika 10. Dijagram aktivnosti - izmjena korisnika*

<br/>


Brisanje zaposlenika je jednostavniji od prethodna dva scenarija iz razloga što validacija nije potrebna. Dohvaća se odabrani zaposlenik iz tablice te se isti briše nakon potvrde od strane korisnika.

[![Dijagram aktivnosti - brisanje korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Brisanje%20korisnika%20-%20Dijagram%20aktivnosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Brisanje%20korisnika%20-%20Dijagram%20aktivnosti.jpg)

*Slika 11. Dijagram aktivnosti - brisanje korisnika*

<br/>

##### Podatkovni tok
Kako bi se korisnik uspješno mogao unijeti u bazu podataka, potrebne su tablice *Korisnik*, *Vrsta_korisnika*, *Odjeli*, *Gradovi* i *Poduzeca*. Podaci iz sviju tih tablica su nam potrebni kako bi mogli ispuniti sve podatke u entitetu Korisnika. Podaci se u sustavu šalju sa sučelja za dodavavnje korisnika u bazu podatak gdje se izvršava upit. Ipak, prije toga potrebno je provjeriti ispravnost unesenih podataka. Kako bi se osiguralo da nema dvostrukih zapisa u bazi podataka, provjeravaju se nužno jedinstveni atributi, OIB i e-mail adresa. Baza podataka vraća povratnu informaciju o (ne)postojanju zapisa. U slučaju postojanja sustav ispisuje grešku, dok se u suprotnom generira nova lozinka za korisnika te se korisnik upisuje u bazu. Pregledniji prikaz toka podataka daje dijagram toka podatak na slici 12.


[![Dijagram toka podataka - dodavanje zaposlenika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Dijagram%20toka%20podataka%20(dodavanje%20zaposlenika).png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Administriranje%20-%20Dijagram%20toka%20podataka%20(dodavanje%20zaposlenika).png)

*Slika 12. Dijagram toka podataka – administriranje*

<br/>


#### 4.1.3. Upravljanje ulogama (Zan Zlender)
Funkcionalnost upravljanja ulogama namijenjena je za korištenje od strane superadministratora. Omogućuje unos novih poduzeća ako je pronađen novi klijent, sa svim potrebnim podacima. Superadministrator unutar sučelja za dodavanje poduzeća unosi podatke o poduzeću. Nakon uspješnog dodavanja poduzeća otvara se sučelje za dodavanje korisnika, taj korisnik predstavlja prvog administratora poduzeća, koji treba biti poslovođa. Po potrebi, superadministrator tada može dodavati još druge administrator po volji.
<br/>

Iz navedenog opisa i ERA dijagrama na Slici 2. iz poglavlja *3. Baza podataka* kreirali smo programsko rješenje dijagram klasa potrebnih za funkcionalnost upravljanja ulogama, prikazano na slici 13.

[![Dijagram klasa - upravljanje ulogama](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Class.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Class.jpg)

*Slika 13. Dijagram klasa – upravljanje ulogama*

<br/>

##### Scenarij dodavanja poduzeća
  1. Superadministrator je prijavljen u sustav
  2. Superadministrator klikne na gumb **Dodaj poduzeće**
  3. Superadministrator unosi sve tražene podatke o poduzeću na formi
  4. Sustav provjerava postojanje unesenih podataka u bazi podataka
  5. Sustav dodaje zapis u bazu podataka
  6. Ispisuje se potvrda uspješnosti unosa
  7. Otvara se sučelje za dodavanje korisnika, u ovom slučaju administratora, i zahtjeva se unos

##### Iznimke:
- 3.a Ukoliko korisnik ne unese ispravan format OIB-a sustav prikazuje grešku.
- 4.a Ukoliko OIB već postoji u bazi podataka sustav prikazuje grešku.
- 7.a Korisniku su onemogućene ostale funkcionalnosti dok ne doda minimalno jednog administratora

<br/>

Upravljanje ulogama zapravo se svodi na dvije glavne aktivnosti: *Dodavanje poduzeća* i *Dodavanje novog administratora*. Kako bi uopće mogao dodati novo poduzeće, superadministrator mora otvoriti sučelje za pregled svih poduzeća. Klikom na gumb za dodavanje poduzeća otvara se sučelje za dodavanje. Nakon upisa podataka i klikom na gumb **Dodaj poduzeće** vrši se upit na bazu gdje se provjerava postojanje poduzeća, ako ne postoji upisuje se novo kreirano poduzeće. Nakon uspješnog kreiranja, automatski se otvara forma za dodavanje zaposlenika. Dodavanje zaposlenika slijedi jednaku logiku kao što je objašnjeno u poglavlju [4.1.2. Administracija korisnika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/wiki/Software-Design-Specification#412-administracija-korisnika-zan-zlender). Kako bi lakše razumjeli slijednu logiku programskog rješenje, razmotrite dijagram slijeda na slici 14.


[![Dijagram slijeda - upravljanje ulogama](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Dijagram%20slijeda.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Dijagram%20slijeda.jpg)


*Slika 14. Dijagram slijeda – upravljanje ulogama*

<br/>

Kao što spomenuli proces upravljanja ulogama sastoji se od dva podprocesa, *dodavanje poduzeća* i *dodavanje administratora*, koji se vrše na dva različita sučelja, *SvaPoduzecaForm* i *DodajNovoPoduzeceForm*. Unutar istih vrše se dvije validacije, validacija ispravnosti OIB-a vrši se na strani klijenta, dok se provjera postojanja OIB-a vrši na strani servera. Prva validacija je uvjet za drugu, zato što je onemogućeno dodavanje poduzeća ako OIB nije ispravno unesen. Jednako tako, ako OIB već postoji, od korisnika se traži da unese jedinstveni OIB. U slučaju da su obje validacije zadovoljeno izvršava se unos novog poduzeća u bazu podataka. Detaljni pregledni prikaz navedenog slučaju možemo promatrati na slici 15, dijagrama aktivnosti. Programsko rješenje dodavanja korisnika jednako  je u slučaju korištenja od strane administrator i superadministratora, izuzev činjenice da superadministrator možemo birati za koje poduzeće želi dodati, dok administrator može samo za ono poduzeće kojem pripada. Slijedno tome aktivnost *Dodaj zaposlenika u bazu* identična je onoj opisanoj u [4.1.2. Administracija korisnika]( https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/wiki/Software-Design-Specification#412-Administracija-korisnika-zan-zlender).  

[![Dijagram aktivnosti - upravljanje ulogama](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Activity%20diagram.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Activity%20diagram.jpg)

*Slika 15. Dijagram aktivnosti – upravljanje ulogama*

<br/>


##### Podatkovni tok
U procesu upravljanja ulogama, odnosno dodavanja poduzeća koriste se tablice *Poduzeca* u kojoj su sadržani svi potrebni podaci za unos novog poduzeća. Superadministrator unutar forme za dodavanje poduzeća unosi OIB i naziv poduzeća te ime i prezime poslovođe poduzeća. Podaci se šalju u bazi radi kontrole postojanja te se finalno upisuju. U drugom, povezanom, procesu dodavanja administratora koriste se još tablice *Korisnici*, *Gradovi*, *Vrste_korisnika* i *Odjeli* kako bi se uspješno mogao unijeti novi korisnik, kao što je opisano u poglavlju  [4.1.2. Administracija korisnika]( https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/wiki/Software-Design-Specification#412-Administracija-korisnika-zan-zlender). Razmjena podataka unutar potrebnog dijela sustava prikazan je sljedećim dijagramom toka podataka.

[![Dijagram tokova podataka - upravljanje ulogama](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Dijagram%20toka%20podataka.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Upravljanje%20ulogama%20-%20Dijagram%20toka%20podataka.png)

*Slika 16. Dijagram tokova podataka – upravljanje ulogama*

<br/>


#### 4.1.4. Raspored smjena zaposlenika (Helena Potočki)

Funkcionalnost rasporeda smjena sastoji se od unosa smjena, unosa rasporeda i pregleda rasporeda smjena. Namijenjena je svim korisnicima aplikacije jer pomoću ove funkcionalnosti zaposlenici dobivaju raspored rada (kako zaposlenici, tako i voditelji odjela). Dodavati smjene mogu samo voditelji odjela za svoj odjel kao i dodavati raspored smjena za zaposlenike. Također, voditelji odjela mogu i poslati raspored u obliku PDF-a zaposlenicima. Zaposlenici mogu raspored vidjeti i na formi *RasporedForm*, no svaki zaposlenik vidi samo svoj raspored dok voditelj vidi sve rasporede. 

Skicu programskog oblika ove funkcionalnosti prikazan je dijagramom klasa na slici 17. 

[![Dijagram klasa - raspored smjena](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/939f8b5cdba71ae2ed5f3a2a2fa809b9bc959258/Documentation/DijagramKlasaRasporedSmjena.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/939f8b5cdba71ae2ed5f3a2a2fa809b9bc959258/Documentation/DijagramKlasaRasporedSmjena.jpg)

*Slika 17. Dijagram klasa – raspored smjena*

Na sljedećem dijagramu na slici 18. prikazan je tok podataka unutar funkcionalnosti rasporeda smjena. 

[![Dijagram toka podataka - raspored smjena](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_RasporedSmjena.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_RasporedSmjena.jpg)

*Slika 18. Dijagram toka podataka – raspored smjena*

Na dijagramu slučajeva korištenja na slici 19. možemo vidjeti što je dozvoljeno zaposleniku, a što voditelju odjela. 

[![Dijagram slučajeva korištenja - raspored smjena](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/UseCase_RasporedSmjena.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/UseCase_RasporedSmjena.jpg)

*Slika 19. Dijagram slučajeva korištenja – raspored smjena*

Na sljedećem dijagramu možemo vidjeti tok procesa dodavanja rasporeda smjena od strane voditelja smjene. 

[![Dijagram slučajeva korištenja - raspored smjena](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_RasporedSmjena.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_RasporedSmjena.jpg)

*Slika 20. Dijagram slijeda – raspored smjena*


#### 4.1.5. Pregled i rezervacija godišnjeg odmora i slobodnih dana (Iva Kozmač)

Funkcionalnost pregleda i rezervacije godišnjeg odmora namijenjena je svim korisnicima aplikacije. Ova funkcionalnost se sastoji od glavne forme na kojoj je kalendar koji prikazuje sve rezervirane i slobodne dane. Korisnici također mogu vidjeti koliko slobodnih dana imaju na godišnjoj bazi, koliko su dana iskoristili te koliko im je slobodnih dana još preostalo. 
Svi korisnici, bili oni zaposlenici, voditelji odjela ili administratori, imaju mogućnost rezervacije godišnjeg odmora. Sa glavne forme ide se na RezervirajGodišnjiOdmorForm, na kojoj se nalaze podaci koje korisnik treba ispuniti i zatim poslati zahtjev. 
Voditelji uz mogućnosti kao i zaposlenici imaju i dodatne mogućnosti. Na glavnoj formi, osim pregleda kalendara, pregleda svojih slobodnih dana i mogućnosti otvaranja forme za slanje zamolbe, imaju i tablicu sa popisom svih zahtjeva. Klikom na neki zahtjev, otvara se nova forma na kojoj je prikaz podataka o korisniku koji je zatražio zamolbu, te može tu zamolbu odobriti ili odbiti. 
Administratori imaju mogućnosti kao i voditelji, samo iz razloga što si oni mogu sami odobriti zamolbu uz dogovor sa voditeljem. 

Kako je to programski zamišljeno može se vidjeti u Dijagramu klasa, na slici 21.

[![Dijagram klasa za godišnji domor](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Class%20-%20Slobodni%20dani.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Class%20-%20Slobodni%20dani.jpg)

*Slika 21. Dijagram klasa – godišnji odmori*

Kako bi se lakše predočilo koje mogućnosti ima koji korisnik možemo vidjeti na Use Case dijagramu, na slici 22.

[![Use Case dijagram za godišnji odmor](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Use%20case%20-%20Godi%C5%A1nji%20odmor.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Use%20case%20-%20Godi%C5%A1nji%20odmor.jpg)

*Slika 22. Dijagram slučajeva korištenja – godišnji odmori*

Slučajevi korištenja prikazani su u dijagramima slijeda.

Dijagram slijeda za voditelja: 

[![Dijagram slijeda za godišnji domor (voditelj)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Slijed%20-%20Godi%C5%A1nji%20odmor%20-%20voditelj.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Slijed%20-%20Godi%C5%A1nji%20odmor%20-%20voditelj.jpg)

*Slika 23. Dijagram slijeda – godišnji odmori (voditelj)*

Dijagram slijeda za zaposlenika: 

[![Dijagram slijeda za godišnji odmor (zapsolenik)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Slijed%20-%20Godi%C5%A1nji%20odmor.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Slijed%20-%20Godi%C5%A1nji%20odmor.jpg)

*Slika 24. Dijagram slijeda – godišnji odmori (zaposlenik)*

Prikaz dijagrama toka podataka za voditelja i administratora: 

[![Dijagram toka podataka - voditelj](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Godi%C5%A1njiOdmor%20(voditelj%2Cadmin).png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Godi%C5%A1njiOdmor%20(voditelj%2Cadmin).png)

*Slika 25. Dijagram toka podataka – godišnji odmori (voditelj i administrator)*

Prikaz dijagrama toka podataka za zaposlenika: 

[![Dijagrm toka podataka - zaposlenik](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Godi%C5%A1njiOdmor.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Godi%C5%A1njiOdmor.png)

*Slika 26. Dijagram toka podataka – godišnji odmori (zaposlenik)*

#### 4.1.6. Statistička obrada za unaprjeđenje poslovanja (Luka Kemenović)

Funkcionalnost statističke obrada za unaprjeđenje poslovanja je zamišljeno kao forma koja omogućuje administratoru uvid u statistiku proizvodnje i prodaje, te omogućuje ispis izvještaja u obliku PDF dokumenta. Prema Use Case Dijagramu - Statistika omogućujemo pregled statistike samo korisniku s ulogom administratora.

[![Use Case Diagram - Statistika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Use%20Case%20Diagram%20-%20Statistika.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Use%20Case%20Diagram%20-%20Statistika.jpg)

*Slika 27. Use Case Diagram - Statistika

Glavna forma za unos uzima unesene podatke o odabranom periodu vremena prikaza statistike. Dll datoteka sadrži metodu za obradu tih podataka. Ona prema unesenima datumima računa period vremena i na tom periodu dohvaća sve narudžbe i zapisnike skladišta. Dll datoteka također sadrži metodu za obradu tih podataka i dobivanja rezultata takve obrade. Primarno fokusirali smo funkcionalnost na obradu zaprimljenih narudžbi i obavljenih narudžbi, odnosno naša metoda vraća postotak, omjer naručenih i izdanih proizvoda. Struktura klasa i dll datoteke najbolje je prikazana u dijagramu klasa - Statistika.

[![Dijagram klasa - Statistika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20klasa%20-%20Statistika.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20klasa%20-%20Statistika.jpg)

*Slika 28. Dijagram klasa - Statistika*

Glavno sučelje zamišljeno je kao podijeljeno sučelje koje uključuje unos perioda vremena preko dva text boxa (DatumOd i DatumDo) i dio forme određen za prikaz rezultata obrade i svih grafičkih prikaza rezultata. Na primjeru prikaza rezultata formira se i izvještaj spreman za ispis u PDF obliku. Same aktivnosti korisnika i operacije koje te aktivnosti povlače najbolje prikazuje dijagram aktivnosti - Statistika.

[![Dijagram aktivnosti - Statistika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20aktivnosti%20-%20Statistika.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20aktivnosti%20-%20Statistika.jpg)

*Slika 29. Dijagram aktivnosti - Statistika*

Na početku prikaza statistike, naša forma automatski povlači prikaz statistike za trenutni dan. Slučajevi do kojih je moguće dolaziti, rad sa bazom podataka i dll datotekom striktno prikazuje kreirani dijagram slijeda - Statistika.

[![Dijagram slijeda - Statistika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20slijeda%20-%20Statistika.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f57d1694b86dd2cd41481c8010379914b181e2b4/Documentation/Dijagram%20slijeda%20-%20Statistika.jpg)

*Slika 30. Dijagram slijeda - Statistika*

Na kraju potrebno je i predočiti neki oblik sheme prikaza prototipa prikaza statistike, za lakše shvaćanje i kasniju implementaciju funkcionalnosti kao što je ova. Naravno, ovo nije finalna shema izgleda, moguće su promjene u kasnijim fazama projekta. Prikaz dizajna i izgleda prikazuje prikaz izgleda - Statistika.

[![Prikaz izgleda - Statistika](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/fe913e2c7328a81925093629c9b4b5fc052cee7a/Documentation/Prikaz%20izgleda%20-%20Statistika.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/fe913e2c7328a81925093629c9b4b5fc052cee7a/Documentation/Prikaz%20izgleda%20-%20Statistika.png)

*Slika 31. Prikaz izgleda - Statistika*

#### 4.1.7. Vođenje evidencije materijala i gotovih proizvoda (Iva kozmač)

Funkcionalnost vođenje evidencije materijala i gotovih proizvoda zamišljena je kako bi se lakše pratile ulazne i izlazne stavke skladišta. Na glavnoj formi nalazila bi se tablica svih materijala i sirovina koje se nalaze u poduzeću, te mogućnost dodavanja novih materijala i sirovina ali tu mogućnost bi imao voditelj odjela. 
Zaposlenici bi imali uz mogućnost pregleda materijala i sirovina i dodavanje zapisa skladišta. Dodavanje zapisa bilo bi omogućeno pomoću nove forme DodajZapisForm. Na toj formi nalazila bi se tablica sa svim ulaznim i izlaznim stavkama i bilo i omogućeno unesti novi zapis. 
Voditelji bi, kao što je i rečeno, imali mogućnost dodavanja naručenih materijala i sirovina te mogućnosti koje imaju i zaposlenici. 

Kako je to programski zamišljeno može se vidjeti u Dijagramu klasa. 

[![Dijagram klasa za skladište](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Class%20-%20StanjeSkladi%C5%A1ta.jpg)](hhttps://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Class%20-%20StanjeSkladi%C5%A1ta.jpg)

*Slika 32. Dijagram klasa - Skladište*

Kako bi se lakše predočilo koje mogućnosti ima koji korisnik možemo vidjeti na Use Case dijagramu, na slici 33.

[![Use Case za skladište](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Use%20case%20-%20StanjeSkladi%C5%A1ta.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Use%20case%20-%20StanjeSkladi%C5%A1ta.jpg)

*Slika 33. Dijagram slučajeva korištenja - Skladište*

Dijagram toka podataka za zaposlenike: 

[![Dijagram toka podataka za skladište - zaposlenik](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Skladi%C5%A1te%20(zaposlenik).png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20Skladi%C5%A1te%20(zaposlenik).png)

*Slika 34. Dijagram toka podataka - Skladište (zaposlenik)*

Dijagram toka podataka za zaposlenike: 

[![Dijagram toka podtaka skladišta - voditelj](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20skladi%C5%A1te%20(voditelj).png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DFD%20-%20skladi%C5%A1te%20(voditelj).png)

*Slika 35. Dijagram toka podataka - Skladište (voditelj)*


#### 4.1.8. Generalne obavijesti i novosti (Luka Kemenović)
Sučelje za prikaz generalnih obavijesti i novosti se otvara s prijavljivanjem u sustav. Prema vrsti korisnika otvara se jedno od dvaju mogućih sučelja. Za zaposlenike se onemogućuje dodavanje nove obavijesti, ali zaposlenici mogu komentirati svaku obavijest. Administratoru i voditelju odjela otvara se posebno sučelje sa svim mogućnostima kao i zaposleniku, samo što je njima omogućeno dodavanje i uređivanje liste obavijesti. Svaka obavijest sadrži svoj naslov, sadržaj, datum i vrijeme objavljivanja, autora obavijesti i svoju listu komentara. Međutim, komentari sadrže samo autora, sadržaj i svoj datum i vrijeme objavljivanja. Svaki entitet obilježen je svojim id brojem, gdje svaki komentar ima vanjski ključ na _id_ iz entiteta _Obavijest_, na taj način znamo koji komentar pripada kojoj obavijesti. Za najbolje razumijevanje organizacije i strukture obavijesti i komentara kreiran je dijagram klasa - Obavijesti i novosti.

[![Dijagram klasa - Obavijesti i novosti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Dijagram%20klasa%20-%20Obavijesti%20i%20novosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Dijagram%20klasa%20-%20Obavijesti%20i%20novosti.jpg)

Slika 36. Dijagram klasa - Obavijesti i novosti

U slučaju uloge zaposlenika, korisniku se na početku prikazuju sve njemu vidljive obavijesti. Nakon prikaza obavijesti korisnik može selektirati pojedinu obavijest, gdje mu se po odabiru otvara lista svih komentara za odabranu obavijest. Nakon selektiranja obavijesti korisnik u text box može unijeti novi komentar za odabranu obavijest te pritiskom na gumb "Objavi" komentar se dodaje u listu komentara. Da bi se aktivnosti bolje razumijele i samo zapisivanje u bazu podataka približilo, kreiran je dijagram aktivnosti - Obavijesti i novosti.

[![Dijagram aktivnosti - Prikaz obavijesti i dodavanje komentara](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20aktivnosti%20-%20Prikaz%20obavijesti%20i%20dodavanje%20komentara.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20aktivnosti%20-%20Prikaz%20obavijesti%20i%20dodavanje%20komentara.jpg)

Slika 37. Dijagram aktivnosti - Prikaz obavijesti i dodavanje komentara

Administrator ili voditelj odjela imaju sve mogućnosti aktivnosti kao i zaposlenik. Međutim, njima je dozvoljeno dodavanje, uređivanje i brisanje obavijesti. Korisnik pritiskom gumba "Nova obavijest" otvara novu formu _DodajObavijestForm_, te u njoj unosi podatke za novu obavijest. Isto tako, selektiranjem određene obavijesti, uz prikaz komentara, administrator ili voditelj odjela ima mogućnost gumba "Uredi" i "Ukloni". Za shvaćanje mogućnosti "Objavi/Uredi/Ukloni" kreiran je dijagram aktivnosti - Obavijesti i novosti, koji specifično pojašnjava navedenu situaciju.

[![Dijagram aktivnosti - Dodavanje obavijesti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20aktivnosti%20-%20Dodavanje%20obavijesti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20aktivnosti%20-%20Dodavanje%20obavijesti.jpg)

Slika 38. Dijagram aktivnosti - Dodavanje obavijesti

Kako korisnik u ulozi zaposlenika može imati prikazanu samo jednu formu _NovostiObavijestiForm_, sljedeći dijagram slijeda - Obavijesti i novosti, pokazuje interakciju (slučajeve korištenja) forme sa korisnikom.

[![Dijagram slijeda - Obavijesti i novosti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20slijeda%20-%20Obavijesti%20i%20novosti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20slijeda%20-%20Obavijesti%20i%20novosti.jpg)

Slika 39. Dijagram slijeda - Obavijesti i novosti

Administrator i voditelji odjela jedini imaju uvid u formu _DodajObavijestForm_, preko nje možemo doći do mogućnosti dodavanja i uređivanja obavijesti. Uređivanje funkcionira na način da se otvara forma s već popunjenim podacima o obavijesti, te nakon ispravka korisnik je dužan spremiti promjene. Međutim, brisanje obavijesti je osmišljeno kao posebni gumb "Ukloni" na samoj obavijesti i nema potrebe otvarati novu formu _DodajObavijestForm_. Svi detalji ovakve mogućnosti opisani su u dijagramu slijeda - Dodavanje/uređivanje/brisanje obavijesti.

[![Dijagram slijeda - Dodavanje_uređivanje_brisanje obavijesti](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20slijeda%20-%20Dodavanje_ure%C4%91ivanje_brisanje%20obavijesti.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Dijagram%20slijeda%20-%20Dodavanje_ure%C4%91ivanje_brisanje%20obavijesti.jpg)

Slika 40. Dijagram slijeda - Dodavanje/uređivanje/brisanje obavijesti

Na kraju potrebno je još definirati sama ograničenja funkcionalnosti. Na Use Case dijagramu - Obavijesti i komentari možemo vidjeti prikaz ograničenja unutar unosa obavijesti i komentara.

[![Use Case Diagram - Obavijesti i komentari](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Use%20Case%20Diagram%20-%20Obavijesti%20i%20komentari.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/3785903542be5ef528874d64861596293da6eb77/Documentation/Use%20Case%20Diagram%20-%20Obavijesti%20i%20komentari.jpg)

Slika 41. Use Case dijagram - Obavijesti i komentari


#### 4.1.9. Zaprimanje narudžbe i kreiranje ponude - prodaja (Helena Potočki)

Funkcionalnost prodaje je podatkovno opsežnija funkcionalnost koja objedinjuje proizvode, narudžbe, ponude i radne naloge te veze između njih. Pri otvaranju forme za Prodaju možemo vidjeti listu proizvoda te gumbe koji vode na ostale forme. Tako dakle postoji forma za narudžbu na kojoj vidimo listu narudžbi te preko nje možemo pristupiti formi za unos narudžbe gdje korisnik (zaposlenik ili voditelj smjene) ima mogućnost dodavanja narudžbe u dogovoru s kupcem. Nakon što se narudžba unese u bazu podataka, neki od zaposlenika prodaje moraju tu narudžbu obraditi na način da izrade ponudu iz te narudžbe. Ponudama se može pristupiti preko forme za prodaju *ProdajaForm* gdje se otvara *PonudaForm* preko koje pristupamo formi za dodavanje ponude. Isto tako pristupamo i formi za radne naloge *RadniNalogForm* te preko nje formi za dodavanje radnog naloga *DodajNalogForm*. Narudžba, ponuda i radni nalog su implementirani na jednak način, stoga su na dijagramima prikazani samo primjeri jednog od njih. 

Na sljedećem dijagramu klasa prikazana je kompletna funkcionalnost Prodaja te sve njezine klase. 

[![Dijagram klasa - Prodaja](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramKlasa_Prodaja.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramKlasa_Prodaja.jpg)

*Slika 42. Dijagram klasa - Prodaja*

Na sljedećem dijagramu prikazan je dijagram toka podataka kod kreiranja narudžbe. 

[![Dijagram toka podataka - narudzba](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_Narudzba.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_Narudzba.jpg)

*Slika 43. Dijagram toka podataka - Narudžba*

Na sljedećoj slici prikazan je dijagram slijeda kod kreiranja narudžbe.

[![Dijagram slijeda - narudzba](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_Narudzba.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_Narudzba.jpg)

*Slika 44. Dijagram slijeda - Narudžba* 

Na sljedećoj slici prikazan je dijagram toka podataka kod kreiranja ponude. 

[![Dijagram toka podataka - ponuda](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_Ponuda.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DTP_Ponuda.jpg)

*Slika 45. Dijagram toka podataka - ponuda* 

Na sljedećoj slici prikazan je dijagram slijeda kod kreiranja radnog naloga. 

[![Dijagram slijeda - radni nalog](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_RadniNalog.jpg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/DijagramSlijeda_RadniNalog.jpg)

*Slika 46. Dijagram slijeda - radni nalog* 


### 4.2. Nefunkcionalni zahtjevi
- jednostavno korištenje
- dizajn
- skalabilnost

## 5. Podešavanje razvojne okoline
Nakon preuzimanja programa, ne bi trebalo biti potrebno ništa dodatno podešavati. Aplikaciju bi trebalo biti moguće pokrenuti u *debug* modu te testirati sa podacima opisanim u poglavlju [6.3 Testni podaci](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/wiki/Software-Design-Specification#63-Testni-podaci). 
<br/>

U suprotnom slučaju potrebno je instalirati sljedeće NuGet pakete:
- **FontAwesome.Sharp** by Awesome Incremented and Contributors verziju v5.15.3
- **MetroModernUI** by Dennis Magno verziju v1.4.0
- **dot-net-transitions** by Uwe Keim verziju v1.2.1
- **EntityFramework** by Microsoft v6.4.4
- **EntityFramework.SqlServerCompact** by Microsoft v6.4.4
- **Microsoft.SqlServer.COnnect** by Microsoft v4.0.08876.1
- **Microsoft.Toolkit.Uwp.Notifications** by Microsoft.Toolkit.dotnetfoundation v7.0.2
- **System.Data.SqlClient** by Microsoft v4.8.2
- **System.Linq** by Microsoft v4.3.0

<br/>

Kako bi instalirali tražene NuGet pakete slijedite ove upute: 

Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution... -> Browse -> Search (Upisati naziv paketa) -> Kliknuti na traženi paket -> Odabrati ispravnu verziju -> Označiti trenutni projekt (HON-ING d.o.o.) -> Install


## 6. Uvođenje programa u rad
### 6.1. Instalacija
Kako bi instalirala ova aplikacija potrebno je pokrenuti čarobnjaka za instalaciju klikom na datoteku **HONINGION.exe**. Potrebno je pratiti uputu na čarobnjaku, nakon čega je aplikacija spremna za korištenje.

### 6.2. Testni podaci
U sljedećoj tablici navedeni su svi testni podaci te uloge koje su im dodijeljene.

| E-mail | Lozinka | Uloga |
| ------ | ------- | ----- |
| zzlender@foi.hr | 1234 | Superadministrator |
| ikozmac@foi.hr | 1234 | Administrator |
| lkemenovic@foi.hr | 1234 | Voditelj Prodaje |
| hpotocki@foi.hr | 1234 | Voditelj Skladišta |
| lpotocki@foi.hr | 1234 | Zaposlenik u skladištu |
| hkemenovic@foi.hr | 1234 | Zaposlenik u prodaji |

## 7. Testiranje
to be continued...
