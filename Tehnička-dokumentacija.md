# 1. Specifikacija korisničkih zahtjeva
## 1.1. Uvod
### 1.1.1. Svrha

Svrha ove specifikacije softverskih zahtjeva je objasniti trenutnim i budućim članovima razvojnog tima što je BidBuddy program, uvid u dizajn i strukturu arhitekture BidBuddy programskog projekta, karakteristike sustava i zahtjeve koje ovaj projekt treba zadovoljiti tokom razvoja projekta da bi ispunio potrebe naručitelje projekta.

### 1.1.2. Opseg

Projekt BidBuddy cilja pojednostaviti i učiniti što pouzdanije provođenje i sudjelovanje u aukcijama za osobe koje se bave aukcijama bilo kojeg obujma. BidBuddy koristiti će se kao klijent-server rješenje gdje korisnici aukcija mogu instalirati klijentsku računalnu aplikaciju  za pristup aukcijama. BitBuddy će se izraditi za platformu Windows u .NET Framework 4.8 razvojnom okviru. Omogučavati će korisnicima da kreiraju,  uređivaju, otkazuju te zatvaraju svoje vlastite aukcije i sudjelovaju na aukcijama drugih korisnika tako da ponude najvišu ponudu ili ponude cijenu pod kojom vlasnik aukcije odmah prihvaća ponudu. Korisnicima ovaj sustav će omogućiti sudjelovanje na aukcijama na daljinu, sigurnu i jednostavnu transakciju između vlasnika aukcije i pobjednika aukcije te obavijesti o statusima aukcija i ponuda.

### 1.1.3. Definicije, akronimi, skraćenice

- BidBuddy - naziv aplikacije
- Aukcija - način prodaje proizvoda u kojem proizvod dobije onaj koji najviše daje (natjecanje)
Ponuda na aukciji - novčana ponuda za koju je zainteresirani kupac spreman dati za proizvod

- Vlasnik aukcije - prodavač, korisnik koji je kreirao aukciju te prodaje proizvod
Početnu ponudu, minimal bid - odnosi se na najmanju cijenu proizvoda, zainteresirani kupac mora najmanje dati taj iznos za proizvod na aukciji kako bi ga kupio
- Cijena za kupnju odmah, instant buy - odnosi se na najveću cijenu proizvoda, ako je zainteresirani kupac spreman dati taj iznos, on odmah kupuje (pobjeđuje) proizvod na aukciji

- Korisnik sustava - običan korisnik koji koristi sustav BidBuddy, može gledati i stvarati svoje aukcije te postavljati ponude

- Administrator sustava (admin)  - može sve što i običan korisnik sustava uz upravljačke mogućnosti kao što su: pregled svih aukcija, pregled i upravljanje korisnicima i oznakama aukcije

### 1.1.4. Reference
Nema referenci.

### 1.1.5. Struktura dokumenta

U poglavlju **1.2. Općeniti opis** opisuje se perspektiva budućeg softverskog proizvoda BidBuddy, njegove glavne funkcije koje će rješenje sadržavati, karakteristike korisnika koji će koristiti sustav, ograničenja koja mogu utjecati na razvoj samog rješenja te pretpostavke i ovisnosti sustava.


U poglavlju **1.3. Funkcionalni zahtjevi** opisuju se funkcionalni zahtjevi za BidBuddy.


U poglavlju **1.4. Nefunkcionalni zahtjevi** opisuju se nefunkcionalni zahtjevi za BudBuddy.


U poglavlju **2. Dizajn softverskog sustava** opisuje se dizajn softverskog sustava BidBuddy sa pripadajućim UML dijagramima.

## 1.2. Općeniti opis

### 1.2.1. Perspektiva proizvoda

Sustav BidBuddy za potrebe svog rada komunicira s bazom podataka, te zbog ograničenja resursa klijentske instance aplikacije se spajaju na adminsku instancu aplikacije koja će se ponaša kao server  za slanje elektroničke pošte i generiranje obavijesti za klijente

### 1.2.2. Funkcije proizvoda
Korisnici sustava BidBuddy mogu očekivati sljedeće funkcionalnosti:
Prijavu i registraciju u sustav zbog ograničenog pristupa i uloga,
Pregled trenutnih aukcija
Kreiranje vlastitih aukcija
Postavljanje ponuda na aukcije
Pisanje recenzija o prodavačima

### 1.2.3. Karakteristike korisnika
Korisnici sustava BidBuddy će biti ljudi koji su zainteresirani za prodaju ili kupnju određenih proizvoda. Pretpostavlja se da će biti srednje razine računalne pismenosti.

### 1.2.4. Ograničenja

Zbog nepostojanja mogućnosti pokretanja serverskog programa na trajnom poslužitelju aplikacije administratora će oponašati serverski operacije za slanje elektroničke pošte i obavještavanja korisnika o promjenama vezanim uz njihove aukcije ili aukcije na kojima oni sudjeluju.

Nadalje, zbog ograničenja baze podataka koju sustav BidBuddy koristi, slike se moraju u bazi spremati na način da ne zauzimaju previše prostora. To znači da će se smanjiti rezolucija te koristiti JPEG kodiranje uz smanjenu kvalitetu. Potrebno je koristiti JPEG kodiranje uz smanjenu kvalitetu (najviše 20%). Potrebno je smanjiti rezoluciju slike tako da ne bude više od 300 x 300 piksela.

### 1.2.5. Pretpostavke i ovisnosti
Ne očekuju se izmjene u radu samog sustava koje bi izazvale promjenu na razini softverskog rješenja. Proces kupnje proizvoda na aukcijama je uobičajen i neće se mijenjati.

### 1.2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 1.3. Funkcionalni zahtjevi
Funkcionalni zahtjevi projekta mogu se naći u sekciji dolje:






Identifikator | FZ-1 
-- | --
Zahtjev | Sustav će omogućiti prijavu i registraciju korisnika
Obrazloženje | Tijekom pokretanja sustava korisnik se mora prijaviti u sustav. Ako korisnik nema korisnički račun mora kliknuti gumb registracija. Na obrascu za registraciju trebaju se popuniti sljedeći podaci: korisničko ime, lozinka, ime i prezime, email, telefon. Sustav provjerava jedinstvenost korisničkog imena i e-mail adrese kako bi se izbjegli dupli računi. Nakon što se korisnik registrira može se prijaviti u sustav sa svojim podacima. Ako korisnik unese netočne podatke za prijavu sustav će ga o tome obavijestiti. Radi sigurnosti lozinke se u bazu podataka spremaju u hashiranom obliku pomoću soli.
Način provjere | Nakon registracije, unose se podaci na formu za prijavu. Ovisno o ispravnosti podataka korisnika se pušta ili ne pušta u sustav.
Prioritet | 5
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-2 
-- | --
Zahtjev | Sustav će omogućiti prikaz trenutnih aktivnih aukcija
Obrazloženje | Korisnik sustava nakon što se prijavi u sustav može vidjeti aukcije koje su u tijeku, može ih pretraživati prema nazivu aukcija i može se sortirati aukcije prema parametrima datuma i iznosu trenutne ponude. Prikazuje se tijek aukcije (listu svih ponuda drugih korisnika). Prikazuje i sve slike proizvoda na aukciji.Korisnik može filtrirati aukcije prema kategorijama, regijama, ako je aukcija od provjerenog korisnika te po korisniku koji je stvorio aukciju.Klikom na gumb za detalje o aukciju otvara se pogled s detaljima kao što su opis aukcijskog artikla, vlasnik aukcije, stanje aukcije, način na koji se može preuzeti artikl, trenutna ponuda i korisnik u tom pogledu može ponuditi svoju ponudu. Admin može vidjeti i pretraživati aukcije svih korisnika koje su u tijeku i one koje su završile.
Način provjere | Nakon prijave u sustav korisnik bi trebao vidjeti sve aktivne aukcije u prikazu aukcija, te na klik na gumb za detalje vidi sve detalje navedene gore u novom pogledu, te može obaviti akciju ponude.
Prioritet | 5
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-3 
-- | --
Zahtjev | Sustav će omogućiti prikaz statističkih podataka završene aukcije
Obrazloženje | Korisnik (kreator aukcije) može nakon završene aukcije vidjeti koliko je bilo ponuditelja, koja je bila najveća i koja je bila najmanja ponuda za određenu aukciju, te pobjednika aukcije. Svaki zapis o ponudi će sadržavati ime i prezime ponuditelja, njegovu ponuđenu svotu, te vrijeme i datum kada je ponudio ponudu. Moći će sortirati i filtrirati po vrijednostima ponuda, te datumu i vremenu ponuda.  Korisnik će moći izvesti podatke u PDF formatu. Detaljnim podacima će se moći pristupiti tijekom detaljnog pregleda aukcije, unutar kojeg će se nalaziti gumb sa nazivom “Detalji aukcije” nakon čega se otvara novi prozor koji će sadržavati dosad navedene vrste podataka. Podaci mogu korisniku pomoći u budućim aukcijama, točnije u procjeni cijena, donošenju strategija, te može procijeniti vlastiti uspjeh.
Način provjere | Otvoriti detaljne podatke, provjeriti podatke. Izvesti podatke u PDF formatu.
Prioritet | 2
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-4 
-- | --
Zahtjev | Sustav će omogućiti upravljanje recenzijama prodavača
Obrazloženje | Nakon što aukcija završi korisnik koji je pobijedio na aukciji može dati recenziju prodavaču. Klikom na “dodaj recenziju” korisnik može napisati recenziju prodavača. Ocjena će se dodijeliti na skali od 1-5. Ocjena odražava zadovoljstvo korisnika iskustvom s prodavačem. Prodavaču se može dodijeliti ocjena i dati kratka recenzija(komentar). Prodavač može vidjeti svoje recenzije i kojoj aukciji ta recenzija pripada. Svaka recenzija je jasno povezana s određenom aukcijom. Na taj način, prodavač zna na koju aukciju se odnosi recenzija.
Način provjere | Klikom na “dodaj recenziju” unosi se recenzija i daje se ocjena prodavaču. Recenzija se mora spremiti i prikazati.
Prioritet | 4
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-5
-- | --
Zahtjev | Sustav će omogućiti obavještavanje korisnika o aukcijama
Obrazloženje | Korisnicima će na mail (koji su naveli tijekom registracije) dolaziti obavijest o svim aukcijama na kojima su sudjelovali. Mail će dolaziti svaki put kada netko ponudi veću cijenu od njihove, kada aukcija bude pri kraju, te kada aukcija završi (zajedno sa statusom njihove ponude). Status ponude se odnosi na to da li su dobili ili izgubili aukciju. Sustav će također omogućiti korisnicima da jednostavno odustanu od primanja obavijesti putem intuitivnog sučelja tijekom pregleda samih aukcija. Ova fleksibilnost u upravljanju obavijestima pridonosi personaliziranom iskustvu korisnika, čineći ih dobro informiranima i aktivnima tijekom cijelog procesa aukcije.
Način provjere | Dati ponudu na aukciji, putem drugog korisnika dati veću ponudu te provjeriti da li je mail stigao i nakon aukcije.Otkazati primanje mailova, provjeriti da li je mail stigao nakon završetka aukcije.
Prioritet | 2
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-6
-- | --
Zahtjev | Sustav će omogućiti korisnicima dodavanje ponuda za aukciju
Obrazloženje | Omogućuje korisnicima aktivno sudjelovanje u aukcijama putem dodavanja vlastitih ponuda. Tijekom trajanja aktivne aukcije, korisnici će imati mogućnost unaprijed definirati svoje ponude, prateći natjecanje i određujući optimalni trenutak za njihovo predstavljanje. Sustav će automatski ažurirati korisnike o statusu njihovih ponuda, obavještavajući ih o eventualnim nadmetanjima i promjenama u tijeku aukcije. Važna značajka sustava je i opcija odustajanja od aukcije, koja je jednostavno dostupna putem gumba "Odustani". Ova opcija omogućuje korisnicima da prilagode svoje sudjelovanje prema trenutnim preferencijama i uvjetima, čime se povećava korisničko iskustvo i kontrola nad procesom natjecanja. Osim toga, sustav će jasno prikazati korisnicima relevantne informacije o aukciji, uključujući trenutnu najvišu ponudu, preostalo vrijeme i ostale ključne parametre kako bi korisnici donosili informirane odluke tijekom sudjelovanja u aukcijama.
Način provjere | Dodati vlastitu ponudu za aukciju, vidjeti da li je ponuda dodana. Odustati od aukcije, provjeriti da li ponuda postoji.
Prioritet | 4
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-7 
-- | --
Zahtjev | Sustav će omogućiti upravljanje vlastitom aukcijom
Obrazloženje | Korisnik sustava treba moći kreirati aukciju u želji da proda neki proizvod. Prilikom kreiranja aukcije, korisnik mora odrediti naziv aukcije, odabrati kategoriju proizvoda, odrediti datum završetka aukcije te odrediti cijenu za početnu ponudu (minimal bid cijena). Korisnik mora odabrati i stanje proizvoda na aukciji (stanja: novo, rabljeno, neispravno). Nadalje, ne nužno, korisnik može aukciji dati opis te dodati slike proizvoda. Korisnik aukciji može dodati najviše 10 slika. Uz cijenu za početnu ponudu, korisnik, ako želi, može odrediti i cijenu za kupnju odmah (instant buy cijena).Nakon što se aukcija kreira, vlasnik aukcije može s aukcijom upravljati. Može naknadno promijeniti naziv aukcije, opis te dodati ili ukloniti slike. Uz to, može promijeniti i stanje aukcije. Ako aukcija završi bez ijedne ponude, to znači da proizvod na aukciji nije prodan te u tom slučaju vlasnik aukcije može ponovno aktivirati aukciju i produljiti datum završetka uz mogućnost promjene početne cijene i cijene za kupnju odmah. Ako aukcija završi uz nekog ponuditelja, aukcija je u stanju obrade uplate kupca. Tada vlasnik aukcije potvrđuje uplatu korisnika te aukcija prelazi u stanje dostavljanja. Nakon što vlasnik aukcije isporuči proizvod, mijenja stanje aukcije u prodano. Ako se ne dobije uplata korisnika, vlasnik aukcije može promijeniti dobitnika, odnosno završiti neuspješno.
Način provjere | Zahtjev je ispunjen ako korisnik može kreirati vlastitu aukciju i priložiti slike svojega proizvoda. Nadalje, korisnik treba moći upravljati sa svojom aukcijom što uključuje ponovnu aktivaciju u slučaju da nema niti jednog ponuđača te mijenjati ostala stanja aukcije.
Prioritet | 5
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-8
-- | --
Zahtjev | Sustav će omogućiti upravljanje transakcijama vezanih uz aukciju
Obrazloženje | Nakon što će aukcija završiti uz nekog zainteresiranog kupca, ona prelazi u stanje čekanja uplate kupca. U tom slučaju, najveći ponuđač, odnosno kupac ima mogućnost izvršenja plaćanja. Kupac ima dva načina plaćanja: virmansko (plaćanje IBAN-om) ili plaćanje karticom. Kod virmanskog plaćanja, korisniku se daje IBAN prodavatelja sa svim potrebnim podacima. Također, radi mogućnosti plaćanja s mobilnim ili internetskim bankarstvom, potrebno je generirati QR kod za skeniranje važećeg formata. Drugi način plaćanje je s karticom. U tom slučaju, kupac unosi svoje osobne podatke (ime, prezime, adresu), broj kartice, datum valjanosti i CVV. Osobni podaci su potrebni radi izvršenja plaćanja te se ne spremaju u bazu.Kupcu mora biti jasno vidljivo stanje o uplati (treba li platiti ili je već platio). S druge strane, prodavač također vidi stanje o uplati kupca.
Način provjere | Zahtjev je ispunjen ako kupac može odabrati željeni način plaćanja i izvršiti ga bilo na način kartičnog plaćanja ili virmanskog. Kupac i prodavatelj mogu vidjeti stanje uplate.
Prioritet | 5
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-9 
-- | --
Zahtjev | Sustav će generirati pogled preporučenih aukcija
Obrazloženje | Na početnom ekranu sustava korisnicima će biti prikazan pogled s nizom preporučenih aukcija. Sustav će odabrati preporučene aukcije temeljem korisnikovih prethodnih sudjelovanja na aukcijama, ovisno o kategorijama tih aukcija.Također će u obzir uzeti korisnikove pretrage unutar platforme te aukcije od vlasnika aukcija od kojih je već kupio proizvode.Ako je korisnik novi ili nema dovoljno podataka za preporuke, sustav će mu ponuditi najtraženije aukcije. Preporuke će se prilagoditi korisničkom profilu kako bi osigurale relevantnost i personalizaciju iskustva.Prilikom prikaza preporučenih aukcija, vidljive su informacije o artiklu, trenutna ponuda te vremena završetka aukcija, a na klik detalja otvara se pogled o detaljima artikala kao i za obične aukcije.
Način provjere | Nakon prijave u sustav korisnik bi trebao vidjeti sve preporučene aukcije u prikazu aukcija, te na klik na gumb za detalje vidi sve detalje navedene gore u novom pogledu, te može obaviti akciju ponude.
Prioritet | 2
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-10 
-- | --
Zahtjev | Sustav će omogućiti upravljanje profila korisnika
Obrazloženje | Prijavljeni korisnici mogu vidjeti svoj profil. Korisnik može vidjeti svoje podatke i urediti ih. Podaci prikazani na profilu su: ime, prezime, email, IBAN, telefon. Na profilu su također prikazani i podaci vezani uz korisnikove aukcije. To uključuje aukcije koje je korisnik kreirano i one na kojima se natjecao. Informacije o aukcijama uključuju datum kreiranja i status aukcije. Na profilu se mogu vidjeti povijesti svih aukcija na kojima je korisnik sudjelovao. To uključuje aukcije koje su završile i one koje su trenutno u tijeku.
Način provjere | Nakon prijave u sustav korisnik može vidjeti svoj profil sa svim podacima. Kada se pokuša urediti neki podatak, klikne se gumb spremi i promjene trebaju biti spremljene.
Prioritet | 3
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-11 
-- | --
Zahtjev | Sustav će omogućiti upravljanje korisničkim računima
Obrazloženje | Admin sustava ima pristup pregledu svih korisnika aplikacije. Sučelje za pregled korisnika treba biti pregledno i omogućavati učinkovito upravljanje korisničkim računima. Admin može sortirati korisnike po statusu (aktivni račun, čeka aktivaciju, deaktiviran), vrsti korisnika (običan korisnik, administrator) i može ih pretraživati po korisničkom imenu.Kako bi korisnik mogao koristiti aplikaciju, nakon registracije korisnika, admin mora potvrditi registraciju. Admin može dodijeliti ili oduzeti ulogu admina drugim korisnicima. Admin može označiti određenog korisnika kao provjerenog (eng. verified), što znači da vlasnik tog korisničkog računa osoba koju administrator smatra vjerodostojnom. Admin može i deaktivirati nečiji račun i napisati razlog zbog kojeg je taj korisnički račun deaktiviran koji će biti prikazan prilikom sljedeće prijave na taj korisnički račun.
Način provjere | Kada se prijeđe na pogled s upravljanjem korisničkih računa administrator mora vidi sve postojeće korisnike, korisnike koje administrator treba potvrditi te sve račune koji su deaktivirani.
Prioritet | 5
Izvor | Naručitelj softverskog rješenja BidBuddy

Identifikator | FZ-12 
-- | --
Zahtjev | Sustav će omogućiti upravljanja oznakama aukcije
Obrazloženje | Oznake aukcije služe tome da pobliže opisuju aukciju, kao i proizvod na aukciji. To uključuje regije i kategorije. Regija ostalim korisnicima daje uvid u lokaciju vlasnika aukcije. Kategorija se odnosi na proizvod na aukciji. Svaka kategorija može imati i podkategorije.Admin može vidjeti, dodavati, uređivati i brisati te oznake. Pri brisanju oznake (ili regije ili kategorije), oznaka se ne može obrisati ako ju koristi barem jedna aukcija. Kategorija se ne može obrisati ako sadrži barem jednu podkategoriju.
Način provjere | Zahtjev je ispunjen ako samo administrator može dodavati, uređivati i brisati regije i kategorije. Ne smije se dozvoliti brisanje regije i kategorije koja se koristi.
Prioritet | 3
Izvor | Naručitelj softverskog rješenja BidBuddy



## 1.4. Nefunkcionalni zahtjevi

**NFZ-1** - Aplikacija mora biti jednostavna za koristiti i koristi do tri obrasca istovremeno, a po mogućnosti 2.

**NFZ-2** - Aplikacija će biti lokalizirana na hrvatskom jeziku te će koristiti Euro za prikaz cijena.

**NFZ-3** - Aplikacija je bazirana na principu ne blokirajućeg programiranja.

**NFZ-4** - Aplikacija će imati ugrađenu dokumentaciju na klik tipke F1 za trenutni obrazac.

**NFZ-5** - Svaki unos korisnika potrebno je provjeriti kako korisnik ne bi mogao srušiti aplikaciju ili unijeti pogrešne podatke. Dakle, svako obavezno polje se mora unijeti i ne smije se dozvoliti prazan unos. Datum koji se unosi mora biti u važećem obliku. Pri unosu potrebno je maknuti razmake na početku i na kraju.

**NFZ-6** - Svaka greška kod unosa se treba javiti korisniku u obliku dijaloga.

**NFZ-7** - BidBuddy aplikacija mora raditi na računalima s operacijskim sustavom Windows 10 ili Windows 11.

# 2. Dizajn softverskog sustava

<img src="https://raw.githubusercontent.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/master-docs/Documentation/arhitektura_rpp.drawio.png?token=GHSAT0AAAAAACMGB45FRF6QHE7UBDTLZM7SZNWS75A">

Dizajn pojedinih dijelova softverskog projekta mogu se naći u sekciji dolje:


<br><br>
## 2.1. FZ1 Dizajn zahtjeva Prijava i registracija



<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ1_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ1_CD.png" alt="CLASS">


## 2.2. FZ2 Dizajn zahtjeva Prikaz aukcija



<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ2_ERA.jpg" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ2_CD.jpg" alt="CLASS">
<img src="
https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20slijeda/FZ2_slijeda.jpg" alt="Dijagram slijeda">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Skice/prikaz-aukcija.jpg" alt="Skica zaslona">


## 2.3. FZ3 Dizajn zahtjeva Prikaz detalja aukcija


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ3_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ3_CD.png" alt="CLASS">


## 2.4. FZ4 Dizajn zahtjeva Upravljanje recenzijama prodavača



<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ4_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ4_CD.png" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20slijeda/FZ4_DijagramSlijeda.png" alt="Dijagram slijeda">



## 2.5. FZ5 Dizajn zahtjeva Obavještavanje korisnika o akcijama


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ5_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ5_CD.png" alt="CLASS">


## 2.6. FZ6 Dizajn zahtjeva Postavi ponudu za proizvod na aukciji


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ6_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ6_CD.png" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20slijeda/FZ6_sequenceDiagram.png" alt="Dijagram slijeda">


## 2.7. FZ7 Dizajn zahtjeva Upravljanje aukcijom


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ7_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ7_CD.png" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20stanja/FZ7_StanjeAukcije.png" alt="STATE">


## 2.8. FZ8 Dizajn zahtjeva Upravljanje transakcijama


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ8_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ8_CD.png" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20slijeda/FZ8_Transakcije.png" alt="OSTALO">


## 2.9. FZ9 Dizajn zahtjeva Prikaz preporuka za aukcije


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ9_ERA.jpg" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ9_CD.jpg" alt="CLASS">


## 2.10. FZ10 Dizajn zahtjeva Upravljanje podataka korisnika


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ10_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ10_CD.png" alt="CLASS">


## 2.11. FZ11 Dizajn zahtjeva Upravljanje korisnika


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ11_ERA.jpg" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ11_CD.jpg" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Skice/FZ11_skica.drawio.png" alt="">


## 2.12. FZ12 Dizajn zahtjeva Upravljanje oznakama aukcija


<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/FZ12_ERA.png" alt="ERA">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/FZ12_CD.png" alt="CLASS">
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20slijeda/FZ12_Kategorije.png" alt="OSTALO">


## 2.13. Kompletni dijagram klasa



<a href="https://raw.githubusercontent.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/master-docs/Documentation/Dijagrami%20klasa/RPP_CD.png?token=GHSAT0AAAAAACK46PKOSAFNUPANOJRLT42MZLM5TEQ">Otvori potpunu sliku</a><br><br>
<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20klasa/RPP_CD.png" alt="">



## 2.14. Kompletni ERA dijagram



<img src="https://github.com/foivz/rpp23-project-kjacmenja21-tpapic21-jmojzes21-drusak21/blob/master-docs/Documentation/Dijagrami%20podataka/RPP_ERA.png" alt="">



