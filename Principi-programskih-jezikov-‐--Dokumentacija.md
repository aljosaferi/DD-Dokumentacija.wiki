# Vmesnik za podatkovno bazo

## Organizacija datotek
Datoteke so zbrane v paketih, razen Main.kt, ki služi izvajanju programa in Main2Test.kt, ki služi testiranju implementiranega OkHttp. 
Paketi, ki sestavljajo vmesnik so sledeči:

<img src="https://github.com/aljosaferi/DD-Dokumentacija/assets/161765353/a6beb3f5-700d-4f0f-b6fb-18753e71d8af" width="350" height="350">

***
## Pridobivanje podatkov
Ta program pridobiva podatke iz lokalne podatkovne baze, ki je dostopna preko HTTP zahtev na naslovu "http://localhost:3001". Uporablja knjižnico OkHttpClient za izvajanje teh zahtev. Ko prejme odgovor, program prebere telo odgovora, ki je v formatu JSON, in ga razčleni v seznam slovarjev. Vsak slovar predstavlja eno restavracijo ali meni, odvisno od zahteve. Ti slovarji se nato pretvorijo v ustrezne objekte in shranijo za nadaljnjo uporabo.

***

## Vmesnik
### Jetpack Compose
Za vmesnik smo uporabili Jetpack Compose, ki je moderna knjižnica za izgradnjo uporabniških vmesnikov v Kotlinu. Jetpack Compose uporablja deklarativni pristop k izgradnji uporabniških vmesnikov, kar pomeni, da opisujemo, kako naj izgleda uporabniški vmesnik, in knjižnica poskrbi za njegovo izrisovanje in posodabljanje, ko se stanje spremeni. V našem primeru smo zgradili vmesnik, ki vključuje navigacijsko vrstico in različne vsebine, ki se prikažejo glede na izbrano možnost v navigacijski vrstici.

Datoteka `Main.kt` je vstopna točka naše aplikacije. Vsebuje dve funkciji: `App` in `main`.

**App funkcija**

`App` je funkcija, označena kot `@Composable`, kar pomeni, da je del Jetpack Compose UI. Ta funkcija je odgovorna za ustvarjanje in upravljanje glavnega uporabniškega vmesnika aplikacije.

V tej funkciji se najprej inicializirajo nekatera stanja, ki jih aplikacija potrebuje za delovanje. To so `clickedNavButton`, `currentContent`, `restaurants` in `isLoading`.

`clickedNavButton` je stanje, ki sledi, ali je bil kliknjen kateri koli gumb v navigacijski vrstici. `currentContent` sledi trenutni izbrani vsebini, ki se prikaže na desni strani navigacijske vrstice. `restaurants` je seznam vseh restavracij, ki so trenutno naložene v aplikaciji. `isLoading` sledi, ali se trenutno izvaja kakšna naloga, ki bi lahko blokirala uporabniški vmesnik.

Nato se izvede zanka, ki preverja, ali so vse restavracije iz `RestaurantList.restaurants` že v seznamu `restaurants`. Če niso, jih doda.

Zadnji del funkcije `App` je `Row` komponenta, ki vsebuje navigacijsko vrstico in vsebino, ki se spreminja glede na izbrano možnost v navigacijski vrstici.

**Main funkcija**

`main` funkcija je vstopna točka naše aplikacije. Ta funkcija kliče `application` funkcijo, ki ustvari novo aplikacijo. Znotraj te funkcije se kliče `Window` funkcija, ki ustvari novo okno. To okno ima naslov "Studentska prehrana vmesnik" in ko se zapre, se aplikacija konča. Znotraj tega okna se kliče funkcija `App`, ki ustvari uporabniški vmesnik naše aplikacije.



Znotraj **interface_components** imamo, kot pove ime, vse komponente oz. datoteke za vmesnik.
![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/161765353/17dbac0e-ef9c-4ca4-9f90-0d9805dff320)
Takoj znotraj njega najdemo datoteke NavBar.kt, ContentSwitcher.kt, ContentSwitch in Colors.kt.

NavBar.kt je datoteka, ki vsebuje kodo za navigacijsko vrstico v aplikaciji. Navigacijska vrstica omogoča uporabniku, da preklaplja med različnimi deli aplikacije.  
Funkcija NavBar
Funkcija NavBar je kompozitna funkcija, ki ustvari navigacijsko vrstico. Ta funkcija sprejme več lambda funkcij kot argumente, ki se izvedejo, ko uporabnik klikne na določen del navigacijske vrstice.
`
@Composable
fun NavBar(
    onClickAddRestaurant: () -> Unit,
    onClickRestaurants: () -> Unit,
    onClickScraper: () -> Unit,
    onClickGenerate: () -> Unit,
    onClickAbout: () -> Unit,
    onClickUsers: () -> Unit
)`
Vsaka lambda funkcija predstavlja dejanje, ki se izvede, ko uporabnik klikne na določen del navigacijske vrstice. Na primer, onClickAddRestaurant se izvede, ko uporabnik klikne na del navigacijske vrstice za dodajanje restavracij.  
Struktura NavBar
NavBar je sestavljen iz več vrstic (Row), ki predstavljajo posamezne dele navigacijske vrstice. Vsaka vrstica vsebuje ikono in besedilo, ki opisuje, kaj ta del navigacijske vrstice počne.  Vsaka vrstica je tudi klikabilna (clickable), kar pomeni, da se ob kliku na to vrstico izvede določena funkcija.  
Barve in oblike
NavBar uporablja različne barve in oblike za prikazovanje svojih elementov. Te vključujejo radialne gradiente za ozadje, zaobljene kotne oblike za robove in sence za vizualni učinek globine.  
Ikone
NavBar uporablja različne ikone za predstavitev različnih delov navigacijske vrstice. Te ikone so del knjižnice Icons.Default in vključujejo ikone za dodajanje restavracij, prikaz seznama restavracij, pridobivanje restavracij z interneta, generiranje naključne restavracije, prikaz vseh uporabnikov in pridobivanje informacij o aplikaciji.

V ContentSwitcher.kt se ... insert here ...

ContentSwitch je enumerand ... insert here ...

V Colors.kt ... insert here ...

Imamo pa še 2 paketa, ki ju tudi najdemo tukaj, to sta elements in tabs.

Znotraj tabs se nahajajo strani, na katere priletimo takrat, ko "tab" oz. vsebino pri navigacijski vrstici. Vsebuje datoteke Users.kt, Scraper.kt, Restaurants.kt, Generate.kt, ErrorContent.kt, AddRestaurant.kt in About.kt. Vsaka služi za prikaz neke vsebine.

V Users.kt ... insert here ...

V Scraper.kt ... insert here ...

... insert here ...

Znotraj elements se nahajajo elementi, ki se uporabljajo znotraj datotek v tabs paketu in kot ime pove so to elementi, kar pa ni razvidno iz imena je pa, da se jih večinoma večkrat uporabi ali pa se samo enkrat uporabi ampak iterira, seveda s par izjem, ki so samo enojen element. V paketu imamo datoteke AddRestaurantMenuItem.kt, MenuItem.kt, RestaurantItem.kt, ShowRestaurants.kt, ShowUsers.kt in User.kt.

V AddRestaurantMenuItem.kt ... insert here ...

V MenuItem.kt ... insert here ...

... insert here ...

Imamo še zadnji paket, ki se nahaja izven elements paketa. Util paket je sestavljen iz "utility" oz. uporabnostnih datotek. To so objekti, ki vsebujejo ... insert here .... Znotraj nje najdemo datoteke CalculateUtil, DatabaseJsonToClass, GenerateUtil, HyperlinkUtil, PushToDatabase.kt (edina datoteka, ki ni objekt), RemoveFromDatabase in ValidityUtil. Kot iz imen že razberemo so datoteke tudi uporabljene za scraper, zato ta koda tukaj ne bo razložena.

V CalculateUtil ... insert here ...

V GenerateUtil ... insert here ...

... insert here ...