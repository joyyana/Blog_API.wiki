
### Opis funkcionalnosti
Projekat obuhvata temu bloga, logikom i slučajevima korišćenja raspolažu registrovani korisnici i admin korisnik.
### Registrovani korisnici imaju sledeće mogućnosti:
1. Registracija (u trenutku registrovanja običan korisnik dobija default slučajeve korišćenja)
2. Prijava JWT tokenom
3. Pretraživanje blog post-ova, tagova, kategorija, komentara (preko query string-a, obavezno se prosleđuje blogPostId jer od blog post-a zavisi prikaz hijerarhije komentara), korisnika (u pitanju je jedan query i u okviru njega se ispituje i vrši prikaz i za admina i za obične korisnike, logika ide u smeru da obični korisnici pretražuju druge profile i prikazuje im se kolekcija blog post id-eva pretraženog korisnika, a admin pored toga, još može da vidi kriptovanu lozinku i kolekciju slučajeva korišćenja dozvoljenih za tog korisnika dok su ova svojstva pri konačnom prikazu običnom korisniku vrednosti null). Paginacija odrađena za sve, osim za pretragu komentara.
Pretraga komentara: 

![1](https://github.com/joyyana/Blog_API/assets/93037003/5b6306f7-13cf-4ee3-867b-071bbfa4dab5)

4. Kreiranje, modifikovanje i brisanje blog post-ova. Prilikom kreiranja blog post-a "Tags" i "Categories" su kolekcije integer-a, a prilikom update-a kolekcija objekata sa svojstvima "NewTagIdsToAdd" i "NewCategoryIdsToAdd". 

![2](https://github.com/joyyana/Blog_API/assets/93037003/29154e59-6864-423b-b7f5-6843d1a41786)

5. Pojedinačno kreiranje taga ili u trenutku update-a blog post-a (mogu se poslati obe vrednosti ili samo jedna: "TagName" odnosi se na novi tag koji korisnik želi da doda i "NewTagIdsToAdd" se odnosi na kolekciju postojećih tagova koje može da dodeli blog post-u)
6. Prikaz jednog blog post-a
7. Prikaz korisničkih podataka - ulogovani korisnik
8. Izmena korisničkih podataka - UPDATE
9. Dodavanje, modifikovanje i brisanje komentara (brisanje komentara radi uspešno, međutim logika nije u potpunosti gotova jer je trebalo da se vrši provera da li je korisnik koji je ulogovan korisnik komentara, jer rekurzivna funkcija se svaki put poziva, a ulogovani korisnik može biti npr. vlasnik parent komentara, ali već sledećim pozivom funkcije će se proveravati child komentari tog parent komentara, a vlasnici tih komentara ne moraju i uglavnom u realnosti nisu isti i samim tim ovaj deo fali, stalno bi se proveravalo da li je ulogovani korisnik korisnik svakog komentara u hijerarhiji)
10. "Like" na komentar ili blog post (obuhvaćeno jednom komandom, u body-ju se šalje ili "CommentId" ili "BlogPostId", sve ostalo se proverava i dobija kroz kod). "Like" je fiksno file id 3.
11. "Unlike" na komentar

### Admin ima sledeće mogućnosti:
1. Prijava JWT tokenom
2. Kreiranje, modifikovanje i brisanje kategorije
3. Kreiranje, modifikovanje i brisanje tagova
4. Dodeljivanje slučajeva korišćenja drugim korisnicima
5. Pretraga blog post-ova, tagova, kategorija, korisnika, komentara
6. Prikaz jednog blog post-a

U okviru ConsoleUseCaseLogger-a, u trenutku kada se zabeleži use case u konzoli, nakon toga sledi kod koji svaki taj zabeleženi use case dodaje u bazu podataka (UseCaseLogs).

## Dizajn baze podataka
Nakon pokretanja migracija, potrebno je importovati sql skriptu.

![blog_database_diagram](https://github.com/joyyana/Blog_API/assets/93037003/fea3ade8-7904-452c-8c81-04b5fd95a280)
