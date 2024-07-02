## Namen študentskega projekta

V okviru projekta **Izgradnja platforme veriženja blokov in njena uporaba pri razvoju digitalnih dvojčkov** smo se odločili za razvoj digitalnega dvojčka trenutne [Študentske prehrane](https://www.studentska-prehrana.si/). Uporabnikom želimo omogočiti hiter in preprost dostop do vseh ponudnikov študentskih obrokov. Spletna stran omogoča hitro iskanje restavracij in filtriranje restavracij, ki ponujajo študentske obroke. Spletna storitev ima na voljo tudi interaktivni zemljevid, ki skupaj z raznimi filtri in opcijo za iskanje restavracij v bližini uporabnikom ponuja širok nabor opcij, kam se lahko zatečejo. Trenutno podpiramo zgolj območje mesta Maribor, vendar lahko to območje hitro razširimo na celotno Slovenijo. 

V ciljno skupino naše aplikacije, sodijo 3 tipi uporabnikov:

* študentje, ki bodo predstavljali glavni delež naših naročnikov. Glavna potreba teh uporabnikov bo hitro in učinkovito iskanje poljubnih restavracij, ki ponujajo študentsko prehrano,

* lastniki restavracij, ki lahko na naši spletni strani zaprosijo za status lastnika, kar jim omogoča objavljanje in urejanje svoje restavracije ter

* administratorji spletne strani in strežnika, ki bodo skrbeli za odobravanje lastnikov restavracije, vzdrževanje baze podatkov in nemoteno delovanje vseh naših storitev

## Opis rešitve

Izdelovanje rešitve se je razdelilo med 4 predmete:

* Spletno programiranje, v okviru katerega smo izdelali spletno aplikacijo, ki je namenjena glavnemu delu uporabnikov in pokrije vse njihove potrebe. Poleg študentov spletna storitev poskrbi tudi za lastnike restavracij, ki lahko zaprosijo za naziv lastnika, kar jim omogoča objavljanje in urejanje restavracije

* Principi programskih jezikov, ki pokrije vse potrebe administratorja. V okviru predmeta smo razvili vmesnik, ki omogoča strganje podatkov, urejanje baze skozi operacije brisanja, dodajanja in potrjevanja lastnikov restavracij

* Prevajanje programskih jezikov, predmet v okviru katerega smo razvili svoj domensko specifičen jezik, ki omogoča pisanje programov za prikazovanje podatkov na zemljevidu in

* Sistemske administracije, pri katerih smo svojo spletno aplikacijo naložili na strežnik, ki je dostopen vsem uporabnikom

## Predpostavke in odvisnosti

### Predpostavke

* Uporabniki imajo dostop do interneta
* Uporabniki bodo uporabljali naprave, kot so računalniki in mobilni telefoni
* Spletna stran je razvita z uporabo [React](https://react.dev/)
* Podatki bodo uporabnikom prikazani preko povezave z bazo

### Odvisnosti

* Količina in kvaliteta podatkov je odvisna od podatkov v bazi, ti pa so odvisni od kakovosti spletne strani Študentske prehrane

## Funkcionalne zahteve projekta

### Pregled restavracij

* Uporabniki imajo na voljo seznam vseh restavracij

### Filtriranje restavracij

* Uporabniki lahko filtrirajo restavracije glede na ceno in oceno
* Uporabniki lahko filtrirajo restavracije glede na značke menijev (vegetarijansko, meso, solata...)

### Pregled restavracij na zemljevidu

* Uporabniki lahko na interaktivnem zemljevidu vidijo restavracije
* Uporabniki lahko ob kliku na restavracijo vidijo osnovne informacije in povezavo do menijev
* Uporabniki lahko iščejo restavracije v svoji bližini

### Iskanje restavracij

* Iskanje restavracij s pomočjo iskalne vrstice
* Iskanje v bližini na zemljevidu, z določitvijo polmera in trenutne lokacije

### Pregled menijev, delovnih časov in ocen restavracij

* Uporabnik lahko vidi vse menije restavracije
* Uporabnik lahko vidi priloge k jedi

### Ocenjevanje restavracij

* Uporabnik lahko oceni restavracijo z zvezdicami od 1-5
* Povprečna ocena je vidna uporabniku

## Zahteve za zunanje vmesnike

### Uporabniški vmesnik

* Uporabniški vmesnik (UI) mora biti intuitiven in enostaven za uporabo, z jasno navigacijo. 
* Vse funkcije morajo biti dostopne z največ štirimi kliki. 
* Oblikovanje mora biti prilagojeno mobilnim napravam in odzivno, da zagotavlja optimalno uporabniško izkušnjo na vseh napravah.

### Strojni vmesnik

* Strojni vmesnik mora podpirati standardne sodobne naprave, kot so osebni računalniki, tablice in pametni telefoni. 
* Strežnik mora imeti zadostno procesorsko moč in pomnilnik za obdelavo podatkov ter podporo za varno shranjevanje uporabniških podatkov.

### Programski vmesnik

* Programski vmesnik (API) mora omogočati integracijo z zunanjimi sistemi, kot so plačilni sistemi in baze podatkov. 
* API mora biti dobro dokumentiran in zagotavljati varno avtentikacijo in avtoriteto za dostop do podatkov.

### Komunikacija

* Sistem mora podpirati več komunikacijskih kanalov, kot so elektronska pošta, SMS sporočila in potisna obvestila, za učinkovito obveščanje uporabnikov o pomembnih dogodkih in posodobitvah.

## Sistemske zahteve

### Prijava in registracija uporabnikov

* Uporabniki morajo imeti možnost enostavne registracije in prijave preko e-pošte ali socialnih omrežij. 
* Sistem mora podpirati tudi funkcionalnosti za obnovitev gesla in preverjanje e-poštnih naslovov.

## Ne-funkcionalne zahteve

### Zmogljivost

* Sistem mora biti sposoben hkratno obdelovati večje število uporabnikov brez opaznega zmanjšanja zmogljivosti. 
* Strežnik mora podpirati obremenitev do 10.000 uporabnikov na uro.

### Varnost

* Sistem mora zagotavljati visoko raven varnosti, vključno s šifriranjem podatkov, zaščito pred napadi DDoS in rednim varnostnim pregledom. 
* Uporabniški podatki morajo biti varno shranjeni in dostop do njih mora biti omejen samo na pooblaščene osebe.

### Uporabnost

* Uporabniški vmesnik mora biti zasnovan z upoštevanjem načel uporabniške izkušnje (UX), da se zagotovi enostavna in intuitivna uporaba. 
* Vse funkcije morajo biti jasno označene in enostavno dostopne.

### Skalabilnost

* Sistem mora biti zasnovan tako, da omogoča enostavno nadgradnjo in širitev, brez potrebe po večjih posegih v osnovno infrastrukturo. 
* Skalabilnost mora omogočati dodajanje novih funkcionalnosti in povečanje kapacitet ob rasti števila uporabnikov.