# 1. Specifikacija korisničkih zahtjeva 
## 1.1 Namjena dokumenta
Ovaj dokument namijenjen je prvenstveno članovima projektnog tima koji su odgovorni za realizaciju funkcionalnosti i provjeru valjanosti cjelokupnog sustava e-Videoteke, ali također i naručitelju aplikacije. Ovaj dokument omogućuje uvid u sve funkcionalne i nefunkcionalne korisničke zahtjeve, te detaljan opis svake od njih. 
## 1.2 Korisnici aplikacije
* Admin - glavna uloga u aplikaciji. Admin uloga ima ovlasti dodijeliti i ukloniti ulogu recenzenta, te upravljanje ulogom registriranih korisnika.
* Recenzent - uloga koja ima ovlasti recenzirati film, odnosno ocijeniti da li je dodani film u skladu s Pravilnikom o dijeljenju filmova.
* Registrirani korisnik - osoba koja je izvršila registraciju u sustav, odnosno kreirala korisnički račun. Registrirani korisnik se nalazi u bazi registriranih korisnika. Registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali i gledanja filmova.
* Neregistrirani korisnik(guest) - osoba koja koristi aplikaciju a još nije izvršila registraciju u sustav, odnosno kreirala korisnički račun. Ne registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali ne i gledanja filmova.

## 1.3 Funkcionalni zahtjevi 

Oznaka|            Naziv             | Opis funkcionalnosti
------| -------------------------    | --------------------
F01   | **Registracija korisnika**       |Omogućuje registraciju svim korisnicima koji se već nisu registrirali kako bi  mogli koristiti sve mogućnosti aplikacije. Podaci koji će bit potrebni prilikom registracije su **Ime,Prezime,Nickname,E-mail,Lozinka**.
F02    | **Prijava korisnika**      | Registrirani korisnik se prijavljuje u aplikaciju preko svojeg E-maila i lozinke.
F03    | **Implementacija windows servisa za pružanje filma**| Unutar Windows operacijskog sustava provjerava se u aplikaciji Service je li aktiviran servis za streamanje filma. Ukoliko servis nije uključen streamanje filma nije omogućeno, ako je servis uključen korisniku omogućuje stremanje filma sa svojeg računala.
F04    | **Odobravanje novih filmova**|Ako korisnik ima ulogu recenzenta  onda ima mogućnost odobravanja film. Film će se odobriti ako je u skladu s Pravilnikom uploadanja filma te će onda bit dostupan za gledanje ,ako nije u skladu s pravilnikom recenzent odbija film te se on uklanja.
F05    | **Dodavanje filma** | Svaki korisnik neovisno o teme dali je registriran ili ne ima mogućnost objaviti filmove koje ima pohranjene na vlastitom računalu dostupan za gledanje. 
F06    | **Statistika** | Administrator ima mogućnost uvida u statistiku aplikacije e-Videoteka, što podrazumijeva prikaz svih filmova u bazi, filtriranje tog popisa (odabirom načina filtriranja, unosom naziva filma ili pak prikaz po korisniku i kategoriji). Također administrator ima uvid u izvješća vezana uz filmove, korisnike, filmove korisnika, te gledanost filmova po korisniku zasebno. 
F07    | **Mogućnost korištenja windows servisa** | Svaki korisnik aplikacije, neovisno o tome da li je registriran ili ne registriran ima mogućnost dijeljenja filmova. Kako bi omogućio korisnicima da gledaju filmove koje je proglasio dostupnima, treba imati uključen odgovarajući windows servis. Ukoliko je windows servis uključen streamanje filmova je omogućeno i vice versa.
F08    | **Pregled dostupnih filmova** | Svaki korisnik aplikacije, neovisno o tome da li je registriran ili ne registriran ima mogućnost da vidi popis filmova koji su trenutno dostupni za gledanje. Ovisno o tome koji korisnici trenutno imaju uključen windows servis koji omogućuje streamanje filma, popis dostupnih filmova u različitim vremenima bit će različit.
F09    | **Upravljanje korisnicima** | Admin, odnosno korisnik s najvišom ulogom u aplikaciji ima mogućnost upravljanja ostalim vrstama uloga. Admin ima mogućnost dodjeljivanja ulogu recenzenta, koji prema ovlastima svoje uloge imaju mogućnost recenziranja filmova. Također, administrator ima mogućnost upravljanja registriranim korisnicima. 
F10    | **Gledanje filma** | Gledanje filma je funkcionalnost koja je dostupna samo registriranim korisnicima, odnosno korisnicima koji imaju kreiran vlastiti korisnički račun te su ulogirani u aplikaciju. Iz popisa trenutno dostupnih filmova, ulogirani korisnik ima mogućnost gledanja filma koji želi gledati.
****
## 1.4 Nefunkcionalni zahtjevi
**Izvedba**
* Aplikacija mora raditi bez iznimka.
* Brza obrada korisničkih podataka.

**Pouzdanost**
* Streamanje filma je omogućeno samo kada korisnik to želi.
* Gledanje filma je omogućeno samo registriranim korisnicima.



**Dizajn**
* User-friendly dizajn - jednostavan dizajn i lako snalaženje u aplikaciji.
* Pomoć korisnicima kroz dodatne upute na njihov zahtjev koji je omogućen pritiskom na odgovarajuću tipku.

**Sigurnost**
* Sigurnost osobnih podataka.
* Provjera svakog filma prilikom dodavanja kako se ne bi narušavao pravilnik.

## 1.5 Korisnička dokumentacija
Na početnoj stranici aplikacije e-Videoteke svaki korisnik ima mogućnost izbora kreiranja vlastitog računa sa kojim pristupa aplikaciji, prijave ukoliko je već postojeći korisnik ili odabira korištenja aplikacije kao gost. U cijeloj aplikaciji implementiran je help koji će korisnika voditi kroz aplikaciju pritiskom na tipku F1. Tijekom korištenja aplikacije, korisniku se mogu javiti odgovarajuće poruke sustava:
1. Prilikom registracije: 
* "Unos ne može biti prazan!" - Ukoliko prilikom kreiranja korisničkog profila korisnik klikne na gumb za pohraniti podatke, a bilo koje polje unosa (jedno ili više) ostavi prazno. Dakle, sva polja moraju biti popunjena.
*  "Korisnik sa tim username-om već postoji!" - Ukoliko prilikom kreiranja korisničkog profila korisnikov odabran username već postoji u bazi korisnika, ali je korišten od strane drugog korisnika.
*  "Lozinke se ne podudaraju!" - Ukoliko prilikom unosa lozinke u polja Lozinka i Ponovljena lozinka korisnik ne unese istu lozinku. Ova procedura je implementirana iz razloga da korisnik prilikom kreiranja profila obrati pažnju da pažljivo unese lozinku, u slučaju da greškom pritisne krivu tipku ili slično.
* "E-mail nije odgovarajućeg formata" - Ukoliko korisnik prilikom kreiranja korisničkog profila u polje za e-mail unese neki niz znakova koji nisu odgovarajućeg oblika. (e-mail mora biti u obliku npr. ivo.ivic@foi.hr).

2. Prilikom prijave:
*  "Unos ne može biti prazan!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a bilo koje polje unosa (jedno ili više) ostavi prazno. Dakle, sva polja moraju biti popunjena.
* "Korisnik ne postoji!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a username koji je unio u polje za username ne postoji u bazi korisnika.
* "Lozinka nije dobra!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a lozinka koju je unio ne odgovara korisniku sa usernameom kojim se pokušava prijaviti. 

3. Prilikom dodavanja novog filma:
* "Unos ne može biti prazan!" - Ukoliko prilikom dodavanja novog filma korisnik klikne na gumb za dodavanje, a neko od polja za unos (jedno ili više) ostavi prazno. Dakle, sva polja moraju biti popunjena. 

***

# 2. Dizajn sustava aplikacije
## 2.1 Arhitektura sustava
[Dominik Brajdić]

Slika prikazuje arhitekturu sustava. Sve što je potrebno korisnicima da koriste aplikaciju je računalo s instaliranim windowsom te stabilna internet veza.
![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/Arhitektura%20sustava.jpg)
 
## 2.2 Dijagram slučajeva korištenja
[Dominik Mujanović]

Kako bismo što jasnije prikazali funkcionalnosti sustava na način da ih korisnik razumije, izradili smo dijagram slučajeva korištenja(eng. Use Case Diagram) koji se nalazi na slici ispod. Dijagram slučajeva korištenja opisuje što sustav radi sa motrišta vanjskog promatrača, te nije bitno kako sustav funkcionira iznutra. Sustav koji se promatra na dijagramu slučajeva korištenja prikazan je pravokutnikom. Učesnici koji se nalaze u međudjelovanju sa tim sustavom nalaze se izvan pravokutnika i to na način da se sa lijeve strane nalaze primarni, a sa desne strane sekundarni. U ovom slučaju, na lijevoj strani se nalaze učesnici guest(ne registrirani korisnik), registrirani korisnik, recenzent te administrator, dok je sa desne strane baza podataka. Primarni korisnici pokreću slučajeve korištenja da bi ostvarili neki cilj ili obavili određene poslove. Slučaj korištenja je skup akcija koje neki sustav može izvesti u međudjelovanju sa korisnicima. Veze između slučaja korištenja i korisnika prikazane su ravnom crtom. Guest ima mogućnost prije svega pregledati korisničke upute kako bi lakše savladao korištenje aplikacije. Odabirom opcije pregledaj dostupne filmove, guest može pregledati one filmove koji su trenutno dostupni za gledanje, a opcijom dodaj film omogućeno mu je da on sam doda film koji je dostupan za gledanje. Odabirom opcije streamaj  film korisnik ima mogućnost streamanja na način da uključi windows servis ako želi, odnosno isključi ako ne želi streamati. Odabirom opcije registriraj se, ima mogućnost kreirati vlastiti korisnički profil, odnosno podatke sa kojima će se kasnije moći prijaviti u sustav, te koristiti mogućnosti gledanja i streamanja filmova. Administrator ima mogućnost upravljati ulogama, odnosno dodijeliti i ukloniti ulogu recenzenta. Recenzent će nakon što dobi ulogu od administratora moći ocijeniti da li je film u skladu sa Pravilnikom o upoadanju filmova, odnosno odobriti film.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/6a2e6a21486a41ce11e94954feb9e5c2c9076e24/Documentation/eVideotekaUseCase.png)


## 2.3 Početni zaslon
### 2.3.1 Dijagram aktivnosti za početni zaslon
Dominik Mujanović]

Prilikom pokretanja aplikacije, inicijalizira se samo sučelje aplikacije nakon čega su pred korisnikom tri opcije: ulogiraj se, registriraj se i guest. Ukoliko se odluči za opciju ulogiraj se, izvršava se aktivnost otvaranja forme za ulogiravanje. Ukoliko je log in uspješan, otvara se početna forma ovisno o ulozi koju ulogiran korisnik ima. Ukoliko se korisnik odluči za registraciju, otvara se forma za registraciju te korisnik može kreirati vlastiti profil. Klikom na opciju Guest, korisnik nastavlja koristiti aplikaciju kao ne registriran korisnik.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/e2f569f49fc23e4c395911e05a0e2f4b81d01ae8/Documentation/dijagramAktivnostiPocetnaForma.jpg)


### 2.3.2 Skica početnog zaslona
* Početni zaslon - početni zaslon aplikacije osmišljen je tako da ispunjava potrebe funkcionalnosti aplikacije prilikom same inicijalizacije (to su registracija, prijava u sustav te korištenje aplikacije kao gost), ali i da bude atraktivan (dizajn sa slikom i stiliziranim gumbima).

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_inicijalizacija_aplikacije.png)

### 

## 2.4 Registracija
### 2.4.1 Dijagram klasa za registraciju
[Dominik Brajdić, Dominik Mujanović]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/DijagramKlasaZaRegistraciju.jpg)

### 2.4.2 Dijagram aktivnosti za registraciju
[Dominik Mujanović]

Dijagram aktivnosti za registraciju pokazuje aktivnosti koje se izvode prilikom samog procesa registracije korisnika u bazu podataka. Sam proces registracije započinje tako da korisnik na glavnoj formi klikne na gumb "Registriraj se" i zatim aplikacija pokrene formu za registraciju. Korisnik zatim  u novoj formi unosi podatke za kreiranje vlastitog profila (ime, prezime, e-mail, korisničko ime i lozinku). U bilo kojem trenu prilikom unosa podataka korisnik se može predomisliti oko registracije i kliknuti na gumb "Odustani" što će rezultirati zatvaranjem forme za registraciju. Nakon što korisnik unese sve podatke, klikne na gumb za potvrdu registracije (Registriraj se), nakon čega se obavlja aktivnost validacije unesenih podataka. Dakle polja za unos ne mogu biti prazna, e-mail mora biti ispravnog oblika (npr. korisnik@foi.hr), te korisničko ime nije validno ako u bazi korisnika već postoji korisnik sa istim nadimkom. Ukoliko je unos neispravan, korisnik je o tome obavješten odgovarajućom porukom, nakon čega i dalje ostaje na istoj formi radi mogućnosti ispravka pogreške, odnosno može ispraviti unijete podatke. Ukoliko su pak svi uneseni podaci ispravni, u bazu podataka se dodaje novi korisnik sa tim podacima, korisnik je obaviješten odgovarajućom porukom, te se forma za registraciju zatvara.


![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/540b43939c497c301607156c0382a111f9121543/Documentation/dijagramAktivnostiRegistrirajSe.jpg)


### 2.4.3 Dijagram slijeda za registraciju 
[Dominik Mujanović]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/5ca35414b130d555eac618ceca430818f2dedcf3/Documentation/dijagramSlijedaRegistracija.jpg)


### 2.4.4 Skica zaslona registracije
* Registracija - zaslon za registraciju omogućit će korisniku pregledno i jasno vidljiva polja za unos, kako bi kreirao vlastiti korisnički račun. 

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_registrirajse.png)



## 2.5 Prijava

### 2.5.1 Dijagram klasa za prijavu
[Dominik Brajdić, Dominik Mujanović]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/dijagramKlasaPrijaviSe.png)


### 2.5.2 Dijagram aktivnosti za prijavu
[Dominik Mujanović]

Dijagram aktivnosti za prijavu prikazuje aktivnosti koje se izvode prilikom prijave korisnika u sustav. Korisnik klikne na gumb "Prijavi se", a zatim se otvori forma za prijavu. Korisnik unosi podatke za prijavu (nickname i lozinku). U svakom trenutku prilikom unošenja podataka za prijavu korisnik ima mogućnost kliknuti gumb "Odustani", nakon čega se zatvara forma za prijavu. Ukoliko korisnik unese podatke i stisne na gumb za potvrdu prijave(Prijavi se), obavlja se aktivnost provjere unesenih podataka (dakle polja za unos ne smiju biti prazna, te u bazi mora postojati registriran korisnik sa unesenim nickname-om i lozinkom). Ukoliko uneseni podaci nisu ispravni, korisnik je o tome obavješten odgovarajućom porukom. Ukoliko su uneseni podaci ispravni, te korisnik postoji u bazi, na temelju uloge korisnika otvara se odgovarajuća forma.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/540b43939c497c301607156c0382a111f9121543/Documentation/dijagramAktivnostiPrijaviSe.jpg)

### 2.5.3 Dijagram slijeda za prijavu
[Dominik Mujanović]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/94cc4dbe85cb4682bda200342097aa658c545270/Documentation/dijagramSlijedaPrijava.jpg)



### 2.5.4 Skica prijave

* Prijava - zaslon prijave osmišljen je na način da sadržava sve potrebne funkcionalnosti za prijavu, uz dodatni tekst koji će biti hiperlink na formu za registraciju, ukoliko korisnik nema kreiran račun. 

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_prijaviSe.png) 


### 2.5.5 Početni zasloni nakon prijave
* Glavna forma za administratora - ukoliko se u sustav prijavi korisnik sa ulogom administratora, dočekat će ga zaslon na slici ispod. Dizajn je također osmišljen da se na zaslonu nalazi neka slika, a pokraj gumbi koji će ispunjavati zahtjeve funkcionalnosti. Administrator će tako moći upravljati korisnicima, otvoriti videoteku ili se odjaviti. Ukoliko pritisne na gumb upravljanje korisnicima, otvorit će se forma za upravljanje korisnicima.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_admin_pocetna.png)

* Glavna forma za recenzenta - ukoliko se u sustav prijavi korisnik koji ima ulogu recenzenta, dočekat će ga forma dizajna sličnog kao glavna forma za administratora, samo sa prilagođenim funkcionalnostima. Tako dakle recenzent pred sobom ima mogućnost odobravanja filmova, videoteke i odjave.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_recenzent_pocetna.png)

* Glavna forma registriranog korisnika - prilikom prijave u sustav korisnika koji ima kreiran profil, bez uloga recenzenta ili administratora, dočekat će sličan zaslon samo sa izmijenjenim funkcionalnostima.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/bff332829c21f2ea98eb463097c79cc01d4efcd4/Documentation/skice_Registriranikorisnikglavnaforma.png)

* Glavna forma za Guest-a - ukoliko korisnik na početnoj formi odabere korištenje aplikacije kao guest, skicom je predviđeno da ga dočeka sljedeći zaslon.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/0c361e2c026726e261a58b34b35654941c016b95/Documentation/skice_guest_glavna_forma.png)

## 2.6 Dodavanje filma

### 2.6.1 Dijagram klasa za dodavanje filma
[Dominik Brajdić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/DodavanjeFilma.jpg)


### 2.6.2 Dijagram aktivnosti za dodavanje filmova
[Dominik Mujanović]

Dijagram aktivnosti za dodavanje filmova prikazuje aktivnosti koje se izvode tijekom procesa dodavanje filma. Sama aktivnost započinje klikom na gumb dodaj film, nakon čega aplikacija otvara novu formu za dodavanje filma. Korisnik unosi osnovne informacije o filmu (naziv, datum, kategoriju), te lokaciju na računalu gdje je film pohranjen. Ukoliko se prilikom dodavanja filma korisnik predomisli i ne želi dodati film, klikom na gumb "Odustani" zatvara se forma za dodavanje filma. 

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/6916a192be285d3c30a742797c3e778409b210b2/Documentation/dijagramAktivnostiDodajFilm.jpg)

### 2.6.3 Dijagram slijeda za dodavanje filma
[Ivan Gadžić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/dijagramSlijedaDodavanjeFilma.jpg)

### 2.6.4 Skica dodavanja filma
* Dodaj film - ukoliko korisnik odluči dodati film, klikom na dodaj film otvorit će se zaslon za dodavanje filma u kojem će unijeti sve potrebne podatke vezane uz dodavanje filma.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_dodaj_film.png)

## 2.7 Gledanje filma
### 2.7.1 Dijagram klasa za gledanje filma
[Dominik Brajdić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/GledanjeFilma.jpg)

### 2.7.2 Dijagram aktivnosti za gledanje filmova
[Dominik Mujanović]

Dijagram aktivnosti za gledanje filmova prikazuje aktivnosti koje se izvode prilikom gledanja filmova. Klikom na gumb videoteka, registriranom korisniku aplikacija otvara formu videoteka u kojoj je prikazan popis trenutno dostupnih filmova. Registrirani korisnik ima mogućnost odabrati film iz popisa i kliknuti gumb za gledanje filma, nakon čega aplikacija otvara formu preko koje će korisnik gledati odabrani film. Tijekom cijele aktivnosti korisnik ima mogućnost izlaska iz videoteke klikom na gumb "Odustani".

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/81d726c1f4c0974ab9237a0f02b9f7e5a2781067/Documentation/dijagramAktivnostiGledanjeFilma.jpg)

### 2.7.3. Dijagram slijeda za gledanje filma 
[Ivan Gadžić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/dijagramSlijedaGledanjeFilma.jpg)

### 2.7.4 Skice videoteke i gledanja filma
* Videoteka - zaslon aplikacije kojem će se prilikom izrade posvetiti posebna pažnja. Na zaslonu će biti prikazani trenutno dostupni filmovi, biti omogućena funkcionalnost upravljanja windows servisom, dodavanje filma te gledanje odabranog filma sa popisa.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_videoteka.png)


* Gledaj film - odabirom filma iz popisa dostupnih filmova, te klikom na gumb gledaj film, otvara se forma u kojem korisnik gleda odabrani film.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_gledaj_film.png)

## 2.8 Upravljanje korisnicima
### 2.8.1 Dijagram aktivnosti upravljanja korisnicima
[Dominik Mujanović]

Dijagram aktivnosti za upravljanje korisnicima prikazuje aktivnosti koje se izvode prilikom upravljanja korisnicima od strane administratora, odnosno dodjeljivanja/uklanjanja uloge recenzenta. U glavnoj formi za administratore, administratoru se klikom na Upravljanje korisnicima otvara forma u kojoj se nalazi popis svih korisnika. Iz tog popisa, administrator odabire korisnika kojem želi dodijeliti/ukloniti ulogu te klikne na gumb za uređivanje. Ukoliko  se u međuvremenu predomisli, klikom na gumb Odustani forma za upravljanje korisnicima se zatvara. Ukoliko stisne uredi, otvara se nova forma za uređivanje, u kojoj se nalaze podaci proslijeđenog profila koji je odabran iz popisa, te administrator ima mogućnost mijenjanja uloge korisnika. Klikom na gumb "Spremi", pohranjuju se promijene, dok se klikom na gumb Odustani administrator vraća na formu upravljanja korisnicima.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/17a779cfe796fcffd4542b6d935230f56648de12/Documentation/dijagramAktivnostiUpravljanjeKorisnicima.jpg)

### 2.8.2 Skica upravljanja korisnicima i izmjene profila
* Upravljanje korisnicima - forma na kojoj administrator ima pregled svih korisničkih računa u bazi korisnika, te odabirom korisnika sa liste i klikom na gumb uredi ima mogućnost uređivanja profila odabranog korisnika.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_upravljanje_korisnicima.png)

* Uredi profil - nakon klika Uredi, administrator će moći vidjeti sve podatke odabranog korisnika u novoj formi, te iz combo boxa odabrati ulogu koju želi dodijeliti odabranom korisniku.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_uredi_korisnika.png)

## 2.9 Odobravanje filmova
### 2.9.1 Dijagram aktivnosti za odobravanje filmova
[Dominik Mujanović]

Dijagram aktivnosti za odobravanje filmova prikazuje koje se sve aktivnosti izvode prilikom recenzentovog odobravanja novog filma. Po defaultu svaki film koji se dodaje u aplikaciju ima svojstvo odobren postavljeno na false, tako dugo dok recenzent ne procijeni da je film u skladu sa Pravilnikom o dodavanju filma i promijeni to svojstvo u true (odobren). Recenzent u izborniku klikne na gumb odobravanje filmova i aplikacija mu otvori formu za popisom filmova koji se nalaze u listi čekanja za odobrenje. Recenzent iz tog popisa ima mogućnost odabrati film, te procijeniti da li je u skladu sa pravilnikom, te ukoliko jest promijeni mu svojstvo o odobren film. Ukoliko pak nije u skladu sa pravilnikom, uklanja film iz popisa filmova. Cijelo vrijeme ima mogućnost izlaska iz forme za odobravanje filmova, klikom na gumb "Odustani".

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/81d726c1f4c0974ab9237a0f02b9f7e5a2781067/Documentation/dijagramAktivnostiOdobravanjeFIlmova.jpg)

### 2.9.2 Dijagram slijeda za odobravanje filmova
[Ivan Gadžić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/dijagramSlijedaOdobravanjeFIlmova.jpg)

### 2.9.3 Skica odobravanja filmova

* Odobravanje filmova - ukoliko recenzent otvori formu za odobravanje filmova pred sobom će imati listu filmova koji čekaju na odobrenje, koje može odobriti ili ukloniti, ili odustati da izađe iz forme za odobravanje.

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4a52a7d86b57329491104d94a7f6e6506c6a1cec/Documentation/skice_odobravanje_filmova.png)

## 2.10 Statistika

### 2.10.1 Dijagram klasa statistika

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/4e0d88b3b9a94e272ed162ca965931b6ed36db8c/Documentation/dijagramklasastatistika.jpg)

### 2.10.2 Model podataka statistika
[Dominik Mujanović]
![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/c59366d7f8d7d5ae18872c1d836af465703373b0/Documentation/statistikapodaci.jpg)

### 2.10.3 Dijagram aktivnosti za statistiku
[Dominik Mujanović]
![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/c59366d7f8d7d5ae18872c1d836af465703373b0/Documentation/dijagramaktivnostistatistika.jpg)



## 2.11 ERA Model

[Dominik Brajdić]

![](https://github.com/foivz/pi22-igadzic-dbrajdic-dmujanovi/blob/master/Documentation/ERA_Model.png)












