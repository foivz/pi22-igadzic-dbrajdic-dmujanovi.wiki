# 1. Specifikacija korisničkih zahtjeva 
## 1.1 Namjena dokumenta
Ovaj dokument namijenjen je prvenstveno članovima projektnog tima koji su odgovorni za realizaciju funkcionalnosti i provjeru valjanosti cjelokupnog sustava e-Videoteke, ali također i naručitelju aplikacije. Ovaj dokument omogućuje uvid u sve funkcionalne i nefunkcionalne korisničke zahtjeve, te detaljan opis svake od njih. 
## 1.2 Korisnici aplikacije
* Admin - glavna uloga u aplikaciji. Admin uloga ima ovlasti dodijeliti i ukloniti ulogu recenzenta, te upravljanje ulogom registriranih korisnika.
* Recenzent - uloga koja ima ovlasti recenzirati film, odnosno ocijeniti da li je dodani film u skladu s Pravilnikom o dijeljenju filmova.
* Registrirani korisnik - osoba koja je izvršila registraciju u sustav, odnosno kreirala korisnički račun. Registrirani korisnik se nalazi u bazi registriranih korisnika. Registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali i gledanja filmova.
* Neregistrirani korisnik(guest) - osoba koja koristi aplikaciju a još nije izvršila registraciju u sustav, odnosno kreirala korisnički račun. Ne registrirani korisnik ima mogućnost dijeljenja filmova, pregled dostupnih filmova, ali ne i gledanja filmova.
## 1.3 Funkcionalni zahtjevi
****
Oznaka|            Naziv             | Opis funkcionalnosti
------| -------------------------    | --------------------
F01   | **Registracija korisnika**       |Omogućuje registraciju svim korisnicima koji se već nisu registrirali kako bi  mogli koristiti sve mogućnosti aplikacije.Podatci koji će bit potrebni prilikom registracije su **Ime,Prezime,Nickname,E-mail,Lozinka**.
F02    | **Prijava korisnika**      | Registrirani korisnik se prijavljuje u aplikaciju preko svojeg E-maila i lozinke.
F03    | **Implementacija windows servisa za pružanje filma**| Korisnik koji ima aktiviran odgovarajući windows servis ima i mogućnost streamanja filmova.
F04    | **Odobravanje novih filmova**|Ako korisnik ima ulogu recenzenta  onda ima mogućnost odobravanja film.Film će se odobriti ako je u skladu s Pravilnikom uploadanja filma te će onda bit dostupan za gledanje ,ako nije u skladu s pravilnikom recenzent odbija film te se on uklanja.
F05    | **Dodavanje filma** | Svaki korisnik neovisno o teme dali je registriran ili ne ima mogućnost objaviti filmove koje ima pohranjene na vlastitom računalu dostupan za gledanje. 
F06    | **Statistika filmova** | Korisnik za svoje filmove upisane u aplikaciju ima mogućnost vidjeti statistiku (koliko puta je film pogledan, koliko ljudi trenutno gleda film, itd.) 
F07    | **Mogućnost korištenja windows servisa** | Korisnik može birati želi li da windwos servis bude uključen ili isključen, za mogućnost streamanja filma. 
F08    | **Pregled dostupnih filmova** |  Pregled trenutno dostupnih filmova za gledanje.
F09    | **Upravljanje korisnicima** | Administrator ima mogućnost upravljati korisnicima, dodijeliti uloge administrator ili recenzent. 
F10    | **Gledanje filma** | Omogućuje se gledanje samo prijavljenim korisnicima dok bi svi korisnici imali pregled. 

## 1.4 Nefunkcionalni zahtjevi