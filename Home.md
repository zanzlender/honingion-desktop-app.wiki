# Honingion

## Informacije o projektu

Honingion je projekt za više vrsta proizvodnih poduzeća. Svako poduzeće dolazi u susret s problemima komunikacije, toka informacija, organizacije djelatnika i njihovih radnih sati te mnogih drugih poteškoća u radu. Aplikacija Honingion je prototipno izrađena za potrebe poduzeća HON-ING d.o.o., ali moguća je i prenamjena za druga poduzeća.

**Članovi tima :**
 - Helena Potočki
 - Iva Kozmač
 - Luka Kemenović
 - Žan Žlender

**Mentor : Zlatko Stapić**

## Detalji projektnog tima

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime
------------  | ------------------- | ----- | ---------------------
Helena Potočki | hpotocki@foi.hr | 0016129570 | HelenaPotocki
Iva Kozmač | ikozmac@foi.hr | 0016133068 | IvaKozmac
Luka Kemenović | lkemenovi@foi.hr | 0016133463 | LukaKemo
Žan Žlender | zzlender@foi.hr | 0016123668 | zanzlender

## Opis domene

Poslovni cilj ovog projekta je napraviti nacrt, arhitekturu i prototip buduće aplikacije za interno korištenje zaposlenika **HON-ING d.o.o.**. Aplikacija bi asistirala zaposlenicima u svakodnevnim aktivnostima u poduzeću te pomogla u informiranju o radu. Aplikacija se sastoji od početnog sučelja za prijavu i autentifikaciju korisnika te se prema tome određuje kojoj skupini korisnika pripada. Prema tome korisniku se otvaraju mogućnosti koje su u domeni njegovih zaduženja. Aplikacija ima mogućnost pregleda rasporeda po smjenama tako da svaki zaposlenik ima uvid u vlastite radne smjene koje određuje i unosi voditelj odjela. Voditelj odjel može i slati raspored smjena putem maila u PDF obliku. Korisnik može birati slobodne dane i rezervirati godišnji odmor prikazanog u obliku kalendara. Omogućiti će se obilježavanje ulaza i izlaza stavki skladišta, čime se postiže efikasnije vođenje evidencije materijala i gotovih proizvoda.
Kako bi se lakše unaprijedilo poslovanje, voditeljima će biti dostupna grafička statistika podataka. Zaposlenici će kroz zajednički news feed moći pratiti obavijesti i novosti koje su bitne za cjelokupno poduzeće. U sklopu odjela *Prodaje*, omogućene su forme za unos narudžbi, unos proizvoda,  kreiranje ponuda i radnih naloga u svrhu ubrzavanja procesa dostavljanja finalnog proizvoda. 

## Specifikacija projekta
Funkcionalnosti, odnosno informacije, koje aplikacija treba sadržavati:
 -  Prijava u sustav
 -  Administriranje zaposlenika (unos/izmjena/dodavanje/uloga zaposlenika i sl.)
 -  Raspored smjena zaposlenika
 -  Pregled i rezervacija godišnjeg odmora i slobodnih dana
 -  Statistika za unaprijeđenje poslovanja 
 -  Vođenje evidencije materijala i gotovih proizvoda
 -  Generalne obavijesti i novosti
 -  Zaprimanje narudžbe i kreiranje ponude 

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Login | Prijava u aplikaciju ovisno o ulozi korinsika (administrator, voditelj, zaposlenici po odjelima, ...), te osmišljavanje načina autentifikacije korisnika. Ova funkcionalnost bila bi zadužena i za sprječavanje zlouporabe podataka prijavljenih korisnika | Žan Žlender
F02 | Administriranje | Osmišljavanje i izrada programskog rješenja za dodavanje korisnika u bazu podataka, administrativni pregled nad ostalim funkcionalnostima i super administracija, odnosno kreacija poduzeća i dodavanje zaposlenika. | Žan Žlender
F03 | Raspored smjena | Kreiranje programskog rješenja pomoću kojeg zaposlenici mogu pratiti svoje smjene koje unosi voditelj odjela, te automatizirano slanje rasporeda putem maila u obliku PDF-a. | Helena Potočki
F04 | Godišnji odmor i slobodni dani | Osmišljavanje i kreiranje kalendara u kojemu zaposlenici mogu proizvoljno rezervirati željene slobodne dane i godišnje odmore. Nakon rezervacije, voditelji odjela odobraaju ili odbijeju zamolbu te ako je prihvačena sprema se u kalendar kako bi bilo vidljivo ostalim zaposlenicima. Dva dana prije završetka, biti će impementirano automatizirano i periodičko slanje e-maila za obavještavanje zaposlenika o završetku godišnjeg odmora/slobodnih dana.  | Iva Kozmač
F05 | Statistika | Osmišljavanje i izrada programskog rješenja za prikaz statističkih podataka u obliku grafikona, te mogućnost izvoza u PDF obliku.| Luka Kemenović
F06 | Vođenje evidencije | Izrada formi za praćenje ulaznih i izlaznih stavki, iz ili u skladište, te praćenje stanja skladišta. Ova funkcionalnost pomaže pri lakšem praćenju evidencije stavki, te omogućava lakše kontroliranje nabave materijala i sirovina. | Iva Kozmač
F07 | Obavijesti i novosti | Kreiranje sučelja za prikaz informacija, obavijesti i novosti u poduzeću. Obavijesti također dolaze u obliku Windows Notifikacija.| Luka Kemenović
F08 | Prodaja | Izrada formi za unos narudžbi, unos proizvoda, kreiranje ponuda prema narudžbama i kreiranje radnih naloga. Također, biti će implementirana mogućnost ispisa formi u PDF oblik. | Helena Potočki
F09 | Upravljanje ulogama | Postojanje superadmina koji bi bio zadužen za dodavanje administratora za određeno poduzeće, te svaki admin pojedinog poduzeća može svojim zaposlenicima davati ovlasti za pojedine funkcije aplikacije. | Žan Žlender

## Opis i plan rada 
Na ovome projektu primijenili smo slijedni pristup podijeljen u 5 faza. Uz praćenje slijeda aktivnosti i analizom zahtijeva sustava kreirali smo raspored projekta. Projekt je pokrenut sastankom tima 20.4.2021. godine, procijenjeni završetak projekta predviđa se 20.6.2021. godine. 

Definirali smo 5 općih faza projekta :

![Gantogram](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/f270fde2c45f321e2012acaa7b2d53185d9d218a/Documentation/Waterfall%20-%20struktura.jpg)

Slika 1. Waterfall - struktura


Redni broj faze | Naziv | Kratki opis 
--------------- | ----- | ----------- 
 1 | Analiza zahtijeva sustava | Analiza svih korisničkih zahtjeva, izrada plana i programa rada, te izrada potrebnih dijagrama i dokumentacije.
 2 | Analiza dizajna sustava | Osmišljavanje sučelja, formi i potrebnih klasa i metoda za sve funkcionalnosti u projektu.
 3 | Razvoj sustava | Vrši se sav rad nad aplikacijom, kreiraju se sučelja i forme te se implementiraju potrebne kalse i metode.
 4 | Testiranje sustava | Testiranje prototipa aplikacije i bilježenje problema ili mogućih poboljšanja.
 5 | Ispravljanje bug-ova | Ispravljanje problema i bug-ova u aplikaciji i implementacija dodatnih rješenja.

Sve aktivnosti i njihovu podjelu najbolje je prikazati kroz projektni gantogram : 

[![Gantogram](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/image.jpeg)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/image.jpeg)

Slika 2. Gantogram

## Troškovnik 

[![Troškovnik](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Tro%C5%A1kovnik.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Tro%C5%A1kovnik.png)

Slika 3. Troškovnik

[![Troškovnik po osobi](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/tro%C5%A1kovnik%20-%20po%20osobi.png)](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/tro%C5%A1kovnik%20-%20po%20osobi.png)

Slika 4. Troškovi po osobi

Fiksni troškovi

Troškovi poslovnog prostora iznose 5.000,00 kn / mjesečno što kroz 3 mjeseca rada iznosi 1.500,00 kn.
Amortizacija za 4 računala čija je vrijednost 20.000,00 kn:
Godišnja amortizacija imovine iznosi 50% što daje mjesečnu amortizaciju od 625,00kn (3 mjeseca = 1.875,00kn)
Amortizacija uključena u cijenu programskog proizvoda je 30% što iznosi 6.000,00kn
Knjigovodstveni troškovi iznose 1000,00kn mjesečno te u cijenu programskog proizvoda uključujemo 15% od tog troška što iznosi 150kn mjesečno  150x3mj = 450kn.

Varijabilni troškovi

Troškovi električne energije iznose 400kn mjesečno od čega u cijenu programskog proizvoda uključujemo 13% što iznosi 52kn mjesečno, odnosno ukupno 156kn. 
Ukupna cijena projekta iznosi 37.080,00kn na što dodajemo fiksne troškove, varijabilne troškove i maržu (25.000,00kn) što tada ukupno iznosi bruto cijena proizvoda:
37.080,00 +1.500,00 + 6.000,00 + 450,00 + 25.000,00 = 70.030,00kn
Bruto cijena: 70.030,00kn
Neto cijena (PDV=25%): 84.537,50kn

***

## Ponuda
Ponudu izrađenu prema definiranim zahtjevima dostupna je na sljedećoj poveznici: [Ponuda 145/21](https://github.com/foivz/pi21-hpotocki-ikozmac-lkemenovi-zzlender/blob/master/Documentation/Ponuda%20145.21.pdf)

***

## Tehnologije i oprema
Glavno integrirano razvojno okruženje u kojoj ćemo razvijati ovu desktop aplikaciju jest *Microsoft Visual Studio 2019, Community Eddition* na *Windows 10* operacijskom sustavu. Za izradu baze podataka koristit će se *SQL Server Management Studio*. Verzioniranje koda vršit će se preko *GitHub-a*, a dokumentaciju preko *GitHub Wiki-ja*. Za sve potrebne dijagrame i slike koristiti ćemo web aplikaciju *Visual Paradigm Community Edition*.
