# 1. Specifikacija korisničkih zahtjeva 
## 1.1 Namjena dokumenta
Ovaj dokument namijenjen je prvenstveno članovima projektnog tima koji su odgovorni za realizaciju funkcionalnosti i provjeru valjanosti cjelokupnog sustava e-Videoteke, ali također i naručitelju aplikacije. Ovaj dokument omogućuje uvid u sve funkcionalne i nefunkcionalne korisničke zahtjeve, te detaljan opis svake od njih. 
## 1.2 Korisnici aplikacije
* Owner - glavna uloga u aplikaciji. Owner uloga ima ovlasti dodijeliti i ukloniti ulogu administrator, te upravljanje ulogom registriranih korisnika.
* Administrator - uloga koja ima ovlasti recenzirati film, odnosno ocijeniti da li je dodani film u skladu s Pravilnikom o dijeljenju filmova.
* Registrirani korisnik - osoba koja je izvršila registraciju u sustav, odnosno kreirala korisnički račun. Registrirani korisnik se nalazi u bazi registriranih korisnika. Registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali i gledanja filmova.
* Neregistrirani korisnik(guest) - osoba koja koristi aplikaciju a još nije izvršila registraciju u sustav, odnosno kreirala korisnički račun. Ne registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali ne i gledanja filmova.
## 1.3 Funkcionalni zahtjevi
Oznaka|Naziv|Opis funkcionalnosti
--------------------------------
F01|Registracija korisnika|Kako bi korisnik mogao koristiti sve mogućnosti aplikacije, morati će se registrirati.Podatci koji će bit potrebni prilikom registracije su Ime,Prezime,Nickname,E-mail,Lozinka.


Oznaka | E-mail adresa (FOI) | JMBAG      | Github korisničko ime
------------  | ------------------- | -----      | ---------------------
Ime i prezime | igadzic@foi.hr      | 0016140379 | geki7
Ime i prezime | dmujanovi@foi.hr    | 0016140519 | dmujanovic
Ime i prezime | dbrajdic@foi.hr     | 0016142693 | DominikB0