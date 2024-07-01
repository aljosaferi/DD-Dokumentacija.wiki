# Scraper podatkov

Scraper podatkov deluje na spletni strani [Študentkse prehrane](https://www.studentska-prehrana.si/). V samem projektu lahko scraper najdemo v paketu z iemnom `scraper`. V samem paketu vidimo več datotek, med njimi so:
* `Scraper`, ki vsebuje razred scraper z vsemi funkcijami za strganje,
* `Restaurant, Menu, User in Tag`, ki so razredi v katere shranimo podatke,
* `UserList ter RestaurantList`, ki sta singleton Razreda, v katerih hranimo seznam vseh restavracij in razredov ter
* `ScraperMainTest.kt`, ki je bil namenjen testiranju delovanja samega scraperja

## Scraper [DD-65](https://kompajler.atlassian.net/browse/DD-65), [DD-66](https://kompajler.atlassian.net/browse/DD-66), [DD-67](https://kompajler.atlassian.net/browse/DD-67), [DD-68](https://kompajler.atlassian.net/browse/DD-68)

V samo funkcijo za strganje podatkov so vključene vse zgoraj navedene naloge v jiri.
```kt
   skrape(HttpFetcher) {      
   request {
        url = "https://www.studentska-prehrana.si/sl/restaurant"
}
```
To je začetek programa, uporabljali bomo knjižnico Scrape.it, najprej podamo url spletne strani, ki jo bomo strgali.
Sledi naslednji del kode:
```kt
             response {
                htmlDocument {
                    div {
                        withClass = "row.restaurant-row"

                        findAll {
                            forEach {
                                val city = it.attributes["data-city"]
                                if (city == "MARIBOR") {
                                    val restaurantName = it.attributes["data-lokal"]             
                                    val restaurantFullPrice = it.attributes["data-cena"]         
                                    val restaurantPayPrice = it.attributes["data-doplacilo"]
                                    val restaurantLongitude = it.attributes["data-lon"]
                                    val restaurantLatitude = it.attributes["data-lat"]
                                    val restaurantAddress = it.attributes["data-naslov"]
                                    val restaurantLink = it.h2 {
                                        withClass = "no-margin.color-blue"
                                        findFirst {
                                            a {
                                                findFirst {
                                                    attribute("href")
                                                }
                                            }
                                        }
                                    }
                                    val redirectLink = "https://www.studentska-prehrana.si" + restaurantLink
                                    //println("Restaurant Link: " + redirectLink)
                                    restaurantLinks.add(Pair(restaurantName, redirectLink))
                                    RestaurantList.add(Restaurant(name = restaurantName!!, fullPrice = restaurantFullPrice!!, payPrice = restaurantPayPrice!!, longitude = restaurantLongitude!!, latitude = restaurantLatitude!!, address = restaurantAddress!!))
                                }
                            }
                        }
                    }
                }
            }
```
Ta funkcija je namenjena pridobivanju povezav in imen restavracij. Prvotno namreč shranimo vse restavracije v seznam `restaurantsLinks`, ki je sestavljen iz para imena restavracije in povezave do njenega spletnega mesta, kjer se potem nahajajo tudi meniji. Prav tako v `RestaurantsList` shranimo restavracijo, ki smo jo trenutno gledali. 

Povezavo do restavracije dobimo iz h2 elementa na spletni strani, to se zgodi tukaj:
```kt
                                    val restaurantLink = it.h2 {
                                        withClass = "no-margin.color-blue"
                                        findFirst {
                                            a {
                                                findFirst {
                                                    attribute("href")
                                                }
                                            }
                                        }
                                    }
                                    val redirectLink = "https://www.studentska-prehrana.si" + restaurantLink
```

V kodi lahko zasledimo več ponavljanj vrstic s tako obliko `val restaurantName = it.attributes["data-lokal"]`. V tem delu kode shranimo določene podatke o restavraciji, ki se nahajajo kar v html elementih spletne strani. To so `ime, polna cena, cena za dijake, longituda, latituda in naslov`. Ti podatki se potem shranijo v seznam, kamor dodamo novo restavracijo `RestaurantList.add(Restaurant(name = restaurantName!!, fullPrice = restaurantFullPrice!!, payPrice = restaurantPayPrice!!, longitude = restaurantLongitude!!, latitude = restaurantLatitude!!, address = restaurantAddress!!))`

Sledi funkcija za strganje vseh ostalih informacij, kot so meniji, delovne ure in telefonske številke, za lažji prikaz bomo kodo opisali s komentarji.

```kt
for (pair in restaurantLinks) {   // za vsak par v restavraciji pogledamo url restavracije
            try {
                skrape(HttpFetcher) {
                    request {
                        url = pair.second      // url uproabimo tukaj, ko scrapamo spletno stran posamezne restavracije
                        timeout = 10000
                    }

                    response {
                        htmlDocument {
                            div {
                                withClass = "col-md-12.margin-top-20"
                                findFirst {
                                    div {
                                        withClass = "col-md-12.text-bold"
                                        findFirst {
                                            val content = text
                                            getWorkingTimesFromString(content).forEach { workingTime ->      // pomožna funkcija, ki bo navedena spodaj, iz stringa poberemo delovne čase, ter jih shrani v spodnih 3 vrsticah

                                                RestaurantList.restaurants.forEach { restaurant ->
                                                    if (restaurant.name == pair.first) {
                                                        restaurant.workingTimes.add(workingTime)
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                            div {   // tukaj je primer iskanja razredov in elementov html strani
                                withId = "menu-list"
                                findFirst {
                                    div {
                                        withClass = "shadow-wrapper"
                                        findAll {
                                            div {
                                                withClass = "col-md-3.pull-right"
                                                findAll {
                                                    img {
                                                        withClass = "pull-right"
                                                        findAll {
                                                            val foodCategorys = attribute("title") //tukaj poberemo kategorije za menije, ter jih shranimo
                                                            val foodCategorysSplit = foodCategorys.split(",")
                                                            foodCategorysSplit.forEach { category ->
                                                                val trimmedCategory = category.trim()
                                                                menuCategory.add(trimmedCategory)
                                                            }
                                                        }
                                                    }
                                                }
                                            }

                                            div {  
                                                withClass = "col.col-md-8.margin-left-10"
                                                findAll {
                                                    h5 {
                                                        findAll {
                                                            val menus = eachText
                                                            menus.forEach { menu ->
                                                                menusList.add(menu)
                                                            }
                                                        }
                                                    }

                                                    ul {  
                                                        withClass = "list-unstyled"
                                                        findAll {
                                                            li {
                                                                findAll {
                                                                    val extras = eachText
                                                                    isWholeNumber((extras.size.toDouble() / 3)) //tukaj smo ugotovili, da je število prilog vedno 3, zato to tudi preverjamo
                                                                    extras.forEach { extra ->  //spodaj shranimo extras pod vsak obrok na voljo
                                                                        if (num == 3) {
                                                                            if (listCounter == 3) {
                                                                                if (fullDishInfoString.isNotEmpty()) {
                                                                                    fullDishInfo.add(fullDishInfoString)
                                                                                }
                                                                                fullDishInfoString = ""
                                                                                listCounter = 0
                                                                            }
                                                                            if (menusList.size != menuCategory.size) {
                                                                                fullDishInfoString += "\n" + menusList[index] + ";CATEGORY UNAVAILABLE;"
                                                                                index++
                                                                                num = 0
                                                                            }
                                                                            else {
                                                                                fullDishInfoString += "\n" + menusList[index] + ";" + menuCategory[index] + ";"
                                                                                index++
                                                                                num = 0
                                                                            }
                                                                        }
                                                                        num++

                                                                        //println(extra)
                                                                        fullDishInfoString += "%%%" + extra
                                                                        listCounter++
                                                                    }
                                                                    if (fullDishInfoString.isNotEmpty()) {
                                                                        fullDishInfo.add(fullDishInfoString)
                                                                        fullDishInfoString = ""
                                                                    }
                                                                }
                                                            }
                                                        }
                                                    }


                                                    RestaurantList.restaurants.forEach { restaurant ->
                                                        if (restaurant.name == pair.first) {  // tukaj gledamo skozi seznam da najdemo restavracijo, ki jo trenutno strgamo, ko jo najdemo dodamo meni
                                                            restaurant.menuListString = fullDishInfo.toMutableList()
                                                            fullDishInfo.clear()
                                                            index = 0
                                                            menusList.clear()
                                                            menuCategory.clear()
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            }

                            div {
                                withClass = "col-md-6"
                                findFirst {
                                    small {
                                        findFirst { // tukaj ven vzamemo telefonsko številko
                                            var phoneNumber = text
                                            phoneNumber = getPhoneNumberFromString(phoneNumber)
                                            //println("Phone number: $phoneNumber")
                                            RestaurantList.restaurants.forEach { restaurant ->
                                                if (restaurant.name == pair.first) {
                                                    restaurant.phoneNumber = phoneNumber
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            } catch (e: it.skrape.selects.ElementNotFoundException) { // del za lovljenje napak
                //println("MENU UNAVAILABLE")
                RestaurantList.restaurants.forEach { restaurant ->
                    if (restaurant.name == pair.first) {
                        //restaurant.menuList.add(Menu("MENU UNAVAILABLE"))
                        restaurant.menuListString.add("MENU UNAVAILABLE")
                    }
                }
            } catch (e: Exception) {
                println("ERROR: ${e.message}")
            }
```

Na koncu še preverimo ali je meni validen, v kolikor ni veljaven dodamo namesto menija `MENU UNAVAILABLE`
```kt
RestaurantList.restaurants.forEach() { restaurant ->
            restaurant.menuListString.forEach { menuString ->
                if (menuString == "MENU UNAVAILABLE") {
                    restaurant.menuList.add(Menu("MENU UNAVAILABLE"))
                } else {
                    restaurant.menuList.add(Menu().menuStringToMenu(menuString))
                }
            }
        }
```

Poleg glavne `scrape` funkcije imamo tudi pomožne.
* pomožna funkcija za telefonske številke
```kt
private fun getPhoneNumberFromString(input: String): String {
        val matchResult = Regex("""\((.*?)\)""").find(input)
        val phoneNumber = matchResult?.groups?.get(1)?.value
        return if (phoneNumber.isNullOrEmpty()) "NO PHONE NUMBER" else phoneNumber
    }
```
* pomožna funkcija za čas
```kt
private fun getTimeFromString(input: String): String {
        val regex = """[0-9]+:[0-9]+ - [0-9]+:[0-9]+""".toRegex()
        return regex.find(input)?.value.toString()
    }
```
* zadnja pomožna funkcija pomaga s shranjevanjem menijev 
```kt
        val regex = """([a-zA-ZčšžČŠŽ]+ : [0-9]+:[0-9]+ - [0-9]+:[0-9]+|[a-zA-ZčšžČŠŽ]+ : [a-zA-Z]+)""".toRegex() // z regex izrazom poberemo 
        val matches = regex.findAll(input)
        val workingTimes = mutableListOf<String>()

        val firstMatch = matches.first()
        val firstWord = firstMatch.value.split(" ")[0]
        val workingHours = getTimeFromString(firstMatch.value)
        if (firstWord == "tednom") {
            workingTimes.add("Ponedeljek : $workingHours")
            workingTimes.add("Torek : $workingHours")
            workingTimes.add("Sreda : $workingHours")
            workingTimes.add("Četrtek : $workingHours")
            workingTimes.add("Petek : $workingHours")

            workingTimes.add(matches.elementAt(1).value)
            workingTimes.add(matches.elementAt(2).value)
        }
        else {
            matches.forEach { matchResult ->
                workingTimes.add(matchResult.value)
            }
        }
        return workingTimes
    }
```

## Menu, Restaurant, User in Tag

```kt
class Menu(
    var dish: String = "", // ime hrane
    var extras: MutableList<String> = mutableListOf(), //eni majo no category
    var category: String = "", // kaj dobiš zrave
    var id: String = "",
    var isInDatabase: Boolean = false,
    var restaurantId: String = "",
    var edited: Boolean = false,
)
```
* tako izgleda menu, ima ime jedi, dodatke, kategorijo, id za bazo, id restavracije kateri pripada in bool vrednosti
```kt
class Restaurant(
    var name : String = "",
    var fullPrice: String = "",
    var payPrice: String = "",
    var longitude: String = "",
    var latitude: String = "",
    var address: String = "",
    var menuListString: MutableList<String> = mutableListOf(), //tu samo shrani menije kot string, tega ne uporablaj nikjer ker je useless
    var menuList: MutableList<Menu> = mutableListOf(), //tu ko jih razcepi na Menu jih da v seznam
    var phoneNumber : String = "",
    var workingTimes: MutableList<String> = mutableListOf(), // vsi so čisto isto zapisani, eni majo sobota/nedelja: zaprto
    var scrapped: Boolean = true,
    var id : String = "",
    var isInDatabase : Boolean = false,
    var edited : Boolean = false,
    var ownerId : String = "",
    var deleted: Boolean = false,
) 
```
* restavracija ima ime, ceno, doplačilo, longitudo, latitudo, naslov, menuListString iz katerega pridobimo menuList, telefonsko številko in ostalo
```kt
class User(
    var id: String = "",
    var username: String = "",
    var firstName: String = "",
    var lastName: String = "",
    var email: String = "",
    var userType: String = "",
    var pendingApproval: String = ""
)
```
* User ima id, ime, priimek, uporabniško ime, email, tip in bool vrednost še čaka na potrditev
* za konec imamo še 2 razreda za seznam
    - UserList
```kt
object UserList {
    val users = mutableListOf<User>()

    fun addUser(user: User) {
        users.add(user)
    }
}
```
   - RestaurantList
```kt
object RestaurantList {
    val restaurants = mutableListOf<Restaurant>()

    fun add(restaurant: Restaurant) =
        restaurants.add(restaurant)
}
```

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

**Main.kt**

Datoteka `Main.kt` je vstopna točka naše aplikacije. Vsebuje dve funkciji: `App` in `main`.

App funkcija

`App` je funkcija, označena kot `@Composable`, kar pomeni, da je del Jetpack Compose UI. Ta funkcija je odgovorna za ustvarjanje in upravljanje glavnega uporabniškega vmesnika aplikacije.

V tej funkciji se najprej inicializirajo nekatera stanja, ki jih aplikacija potrebuje za delovanje. To so `clickedNavButton`, `currentContent`, `restaurants` in `isLoading`.

`clickedNavButton` je stanje, ki sledi, ali je bil kliknjen kateri koli gumb v navigacijski vrstici. `currentContent` sledi trenutni izbrani vsebini, ki se prikaže na desni strani navigacijske vrstice. `restaurants` je seznam vseh restavracij, ki so trenutno naložene v aplikaciji. `isLoading` sledi, ali se trenutno izvaja kakšna naloga, ki bi lahko blokirala uporabniški vmesnik.

Nato se izvede zanka, ki preverja, ali so vse restavracije iz `RestaurantList.restaurants` že v seznamu `restaurants`. Če niso, jih doda.

Zadnji del funkcije `App` je `Row` komponenta, ki vsebuje navigacijsko vrstico in vsebino, ki se spreminja glede na izbrano možnost v navigacijski vrstici.

Main funkcija

`main` funkcija je vstopna točka naše aplikacije. Ta funkcija kliče `application` funkcijo, ki ustvari novo aplikacijo. Znotraj te funkcije se kliče `Window` funkcija, ki ustvari novo okno. To okno ima naslov "Studentska prehrana vmesnik" in ko se zapre, se aplikacija konča. Znotraj tega okna se kliče funkcija `App`, ki ustvari uporabniški vmesnik naše aplikacije.

**Interface_components**

Znotraj `interface_components` imamo, kot pove ime, vse komponente oz. datoteke za vmesnik.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/161765353/17dbac0e-ef9c-4ca4-9f90-0d9805dff320)

Takoj znotraj njega najdemo datoteke NavBar.kt, ContentSwitcher.kt, ContentSwitch in Colors.kt.

**NavBar.kt**

`NavBar.kt` je datoteka, ki vsebuje kodo za navigacijsko vrstico v aplikaciji. Navigacijska vrstica omogoča uporabniku, da preklaplja med različnimi deli aplikacije.
Funkcija `NavBar` je kompozitna funkcija, ki ustvari navigacijsko vrstico. Ta funkcija sprejme več lambda funkcij kot argumente, ki se izvedejo, ko uporabnik klikne na določen del navigacijske vrstice.

```kotlin
@Composable
fun NavBar(
    onClickAddRestaurant: () -> Unit,
    onClickRestaurants: () -> Unit,
    onClickScraper: () -> Unit,
    onClickGenerate: () -> Unit,
    onClickAbout: () -> Unit,
    onClickUsers: () -> Unit
)
```

Vsaka lambda funkcija predstavlja dejanje, ki se izvede, ko uporabnik klikne na določen del navigacijske vrstice. Na primer, `onClickAddRestaurant` se izvede, ko uporabnik klikne na del navigacijske vrstice za dodajanje restavracij.

Struktura NavBar

`NavBar` je sestavljen iz več vrstic (`Row`), ki predstavljajo posamezne dele navigacijske vrstice. Vsaka vrstica vsebuje ikono in besedilo, ki opisuje, kaj ta del navigacijske vrstice počne.  Vsaka vrstica je tudi klikabilna (`clickable`), kar pomeni, da se ob kliku na to vrstico izvede določena funkcija.

Barve in oblike

`NavBar` uporablja različne barve in oblike za prikazovanje svojih elementov. Te vključujejo radialne gradiente za ozadje, zaobljene kotne oblike za robove in sence za vizualni učinek globine.

Ikone

`NavBar` uporablja različne ikone za predstavitev različnih delov navigacijske vrstice. Te ikone so del knjižnice `Icons.Default` in vključujejo ikone za dodajanje restavracij, prikaz seznama restavracij, pridobivanje restavracij z interneta, generiranje naključne restavracije, prikaz vseh uporabnikov in pridobivanje informacij o aplikaciji.

**ContentSwitcher.kt**

`ContentSwitcher.kt` je datoteka, ki vsebuje kodo za preklapljanje vsebine v aplikaciji glede na izbrano možnost v navigacijski vrstici. Ta komponenta upravlja različne vsebine, kot so dodajanje restavracij, prikaz seznama restavracij, scraper, generiranje naključne restavracije, prikaz informacij o aplikaciji in prikaz uporabnikov.

Funkcija `ContentSwitcher` je kompozitna funkcija, ki sprejema več stanj in trenutno izbrano vsebino ter na podlagi teh podatkov prikaže ustrezno vsebino.

```kotlin
@Composable
fun ContentSwitcher(
    clicked: MutableState<Boolean>,
    restaurants: MutableList<Restaurant>,
    isLoading: MutableState<Boolean>,
    currentContent: ContentSwitch
)
```

Struktura ContentSwitcher

`ContentSwitcher` uporablja komponento `Box`, ki služi kot posoda za različne vsebine. Ta komponenta ima različne modifikatorje za senčenje, obrobe, ozadje in obliko.

Stanja in vsebine

`ContentSwitcher` preverja stanje `clicked` in `currentContent`, da določi, katero vsebino prikaže. Če je stanje `clicked` ali ni `clicked`, prikaže ustrezno vsebino na podlagi trenutne izbrane vsebine:

- `ContentSwitch.AddRestaurants`: prikaz vsebine za dodajanje restavracij.
- `ContentSwitch.Restaurants`: prikaz seznama restavracij.
- `ContentSwitch.Scraper`: prikaz scraper vsebine.
- `ContentSwitch.Generate`: prikaz vsebine za generiranje naključne restavracije.
- `ContentSwitch.About`: prikaz informacij o aplikaciji.
- `ContentSwitch.Users`: prikaz seznama uporabnikov.
- `ContentSwitch.ErrorContent`: prikaz vsebine za napake.

Barve in oblike

`ContentSwitcher` uporablja radialne gradientne barve za ozadje in zaobljene kotne oblike za robove, kar izboljša vizualno privlačnost komponent.

**ContentSwitch**

`ContentSwitch` je `enum class`, ki definira različne vsebine, ki jih aplikacija lahko prikaže. Ta razred vsebuje vsebino, ki je na voljo za preklapljanje v navigacijski vrstici.

```kotlin
enum class ContentSwitch {
    AddRestaurants,
    Restaurants,
    Scraper,
    Generate,
    About,
    Users,
    ErrorContent
}
```

**Colors.kt**

`Colors.kt` je datoteka, ki definira različne barve, uporabljene v aplikaciji. Te barve so uporabljene za gradiente, besedilo, ozadje in druge vizualne elemente v aplikaciji.

Definicije barv

```kotlin
val gradientColorLighter = Color.White // v preteklosti se uporabljal za elemente, ki so obkroženi s primarno barvo
val gradientColorDarker = Color.White // v preteklosti temnejši del gradienta
val neutralColorLight = Color(0xFFedf4f5) // za testiranje
val backgroundGradientColorLighter = Color(0xFF83002A) // v preteklosti se uporabljal za elemente z gradientom
val backgroundGradientColorDarker = Color(0xFF83002A) // v preteklosti se uporabljal za elemente z gradientom
val textColorDark = Color.Black // za črn text (največ uporaben za testiranje)
val textColor = Color(0xFF83002A) // uporaba znotraj vnosnih polj
val elementGradientColorLighter = Color(0xFF83002A) // uporaba za elemente ali ozadja z gradientom
val elementGradientColorDarker = Color(0xFF83002A) // uporaba za elemente ali ozadja z gradientom
val innerElementsTextColorLighter = Color(0xFF30c3fe) // v preteklosti se je uporabljal za besedilne notranje elemente
val innerElementsTextColorDarker = Color(0xFF009ede) // v preteklosti se je uporabljal za besedilne notranje elemente
val errorColor = Color.Red // za testiranje
```

Imamo pa še 2 paketa, ki ju tudi najdemo tukaj, to sta elements in tabs.

Znotraj tabs se nahajajo strani, na katere priletimo takrat, ko "tab" oz. vsebino pri navigacijski vrstici. Vsebuje datoteke Users.kt, Scraper.kt, Restaurants.kt, Generate.kt, ErrorContent.kt, AddRestaurant.kt in About.kt. Vsaka služi za prikaz neke vsebine.

**Users.kt**

`Users.kt` je datoteka, ki vsebuje kodo za prikazovanje uporabnikov v aplikaciji. Ta komponenta omogoča prikaz seznama uporabnikov, ki so trenutno registrirani v aplikaciji.

Funkcija `Users`

Funkcija `Users` je kompozitna funkcija, ki ustvari pogled za prikazovanje uporabnikov. Ta funkcija ne sprejme nobenih argumentov, saj se podatki o uporabnikih pridobijo neposredno iz baze podatkov.

```kotlin
@Composable
fun Users()
```

Prikazovanje uporabnikov

Seznam uporabnikov se prikaže z uporabo funkcije `ShowUsers`, ki sprejme seznam uporabnikov kot argument. Ta funkcija prikaže vsakega uporabnika v ločeni vrstici, skupaj z njegovimi podrobnostmi.

```kotlin
ShowUsers(state = state, users = UserList.users, refresh = refresh)
```

Obvladovanje stanja

Funkcija `Users` uporablja več stanj za obvladovanje različnih aspektov prikaza. To vključuje `isLoading` za sledenje, ali se podatki trenutno nalagajo, in `users` za shranjevanje trenutnega seznama uporabnikov.

Barve in oblike

`Users` uporablja različne barve in oblike za prikazovanje svojih elementov. Te vključujejo transparentno ozadje za glavno polje in različne odtenke sive za različne elemente uporabniškega vmesnika.

**Scraper.kt**

`Scraper.kt` je datoteka, ki vsebuje kodo za pridobivanje podatkov o restavracijah iz interneta. Ta komponenta omogoča pridobivanje novih restavracij in njihovo dodajanje v seznam restavracij v aplikaciji.

## Funkcija `Scraper`

Funkcija `Scraper` je kompozitna funkcija, ki ustvari pogled za pridobivanje restavracij. Ta funkcija sprejme seznam restavracij in stanje nalaganja kot argumente.

```kotlin
@Composable
fun Scraper(restaurants: MutableList<Restaurant>, isLoading: MutableState<Boolean>)
```

Pridobivanje restavracij

Pridobivanje restavracij se izvede z uporabo funkcije `ShowRestaurants`, ki sprejme seznam restavracij kot argument. Ta funkcija prikaže vsako restavracijo v ločeni vrstici, skupaj z njenimi podrobnostmi.

```kotlin
ShowRestaurants(state = state, restaurants = RestaurantList.restaurants, refresh = refresh)
```

Obvladovanje stanja

Funkcija `Scraper` uporablja več stanj za obvladovanje različnih aspektov prikaza. To vključuje `isLoading` za sledenje, ali se podatki trenutno nalagajo, in `restaurants` za shranjevanje trenutnega seznama restavracij.

Barve in oblike

`Scraper` uporablja različne barve in oblike za prikazovanje svojih elementov. Te vključujejo transparentno ozadje za glavno polje in različne odtenke sive za različne elemente uporabniškega vmesnika.

**Restaurants.kt**

`Restaurants.kt` je datoteka, ki vsebuje kodo za prikazovanje restavracij v aplikaciji. Ta komponenta omogoča prikaz seznama restavracij, ki so trenutno shranjene v aplikaciji.

Funkcija `Restaurants`

Funkcija `Restaurants` je kompozitna funkcija, ki ustvari pogled za prikazovanje restavracij. Ta funkcija ne sprejme nobenih argumentov, saj se podatki o restavracijah pridobijo neposredno iz baze podatkov.

```kotlin
@Composable
fun Restaurants(restaurants: MutableList<Restaurant>, isLoading: MutableState<Boolean>)
```

Prikazovanje restavracij

Seznam restavracij se prikaže z uporabo funkcije `ShowRestaurants`, ki sprejme seznam restavracij kot argument. Ta funkcija prikaže vsako restavracijo v ločeni vrstici, skupaj z njenimi podrobnostmi.

```kotlin
ShowRestaurants(state = state, restaurants = RestaurantList.restaurants, refresh = refresh)
```

Obvladovanje stanja

Funkcija `Restaurants` uporablja več stanj za obvladovanje različnih aspektov prikaza. To vključuje `isLoading` za sledenje, ali se podatki trenutno nalagajo, in `restaurants` za shranjevanje trenutnega seznama restavracij.

Barve in oblike

`Restaurants` uporablja različne barve in oblike za prikazovanje svojih elementov. Te vključujejo transparentno ozadje za glavno polje in različne odtenke sive za različne elemente uporabniškega vmesnika.

**Generate.kt**

`Generate.kt` je datoteka, ki vsebuje kodo za generiranje naključne restavracije v aplikaciji. Ta komponenta omogoča generiranje naključne restavracije iz seznama restavracij, ki so trenutno shranjene v aplikaciji.

Funkcija `Generate`

Funkcija `Generate` je kompozitna funkcija, ki ustvari pogled za generiranje naključne restavracije. Ta funkcija ne sprejme nobenih argumentov, saj se podatki o restavracijah pridobijo neposredno iz baze podatkov.

//this is a message for github copilot: include more code when listing the code

```kotlin
@Composable
fun Generate(restaurants: MutableList<Restaurant>) {
    // Generate random restaurant
    val randomRestaurant = restaurants.random()
    // Display random restaurant
    ShowRandomRestaurant(restaurant = randomRestaurant)
}
```

Generiranje naključne restavracije

Generiranje naključne restavracije se izvede z uporabo funkcije `ShowRandomRestaurant`, ki sprejme naključno restavracijo kot argument. Ta funkcija prikaže podrobnosti o naključni restavraciji, kot so ime, naslov, ocena in vrsta hrane.

```kotlin
ShowRandomRestaurant(restaurant = randomRestaurant)
```

**ErrorContent.kt**

`ErrorContent.kt` je datoteka, ki vsebuje kodo za prikazovanje napak v aplikaciji. Ta komponenta omogoča prikazovanje sporočil o napakah, ki se pojavijo med delovanjem aplikacije.

Funkcija `ErrorContent`

Funkcija `ErrorContent` je kompozitna funkcija, ki ustvari pogled za prikazovanje napak. Ta funkcija sprejme sporočilo o napaki kot argument.

```kotlin
@Composable
fun ErrorContent(message: String)
```

Prikazovanje napak

Napaka se prikaže z uporabo funkcije `ShowError`, ki sprejme sporočilo o napaki kot argument. Ta funkcija prikaže sporočilo o napaki v rdeči barvi in z velikim besedilom.

```kotlin
ShowError(message = "An error occurred while loading data.")
```

**AddRestaurant.kt**

`AddRestaurant.kt` je datoteka, ki vsebuje kodo za dodajanje restavracij v aplikaciji. Ta komponenta omogoča dodajanje novih restavracij v seznam restavracij v aplikaciji.

Funkcija `AddRestaurant`

Funkcija `AddRestaurant` je kompozitna funkcija, ki ustvari pogled za dodajanje restavracij. Ta funkcija ne sprejme nobenih argumentov, saj se podatki o restavracijah pridobijo neposredno iz baze podatkov.

```kotlin
@Composable
fun AddRestaurant()
```

Dodajanje restavracij

Dodajanje restavracij se izvede z uporabo funkcije `AddRestaurantMenuItem`, ki sprejme seznam restavracij kot argument. Ta funkcija prikaže polje za vnos podatkov o restavraciji, kot so ime, naslov, ocena in vrsta hrane.

```kotlin
AddRestaurantMenuItem(state = state, restaurants = RestaurantList.restaurants, refresh = refresh)
```

Obvladovanje stanja

Funkcija `AddRestaurant` uporablja več stanj za obvladovanje različnih aspektov prikaza. To vključuje `isLoading` za sledenje, ali se podatki trenutno nalagajo, in `restaurants` za shranjevanje trenutnega seznama restavracij.

**About.kt**

`About.kt` je datoteka, ki vsebuje kodo za prikazovanje informacij o aplikaciji. Ta komponenta omogoča prikazovanje informacij o aplikaciji, kot so avtorji, verzija in licenca.

Funkcija `About`

Funkcija `About` je kompozitna funkcija, ki ustvari pogled za prikazovanje informacij o aplikaciji. Ta funkcija ne sprejme nobenih argumentov, saj se podatki o aplikaciji pridobijo neposredno iz baze podatkov.

```kotlin
@Composable
fun About()
```

Prikazovanje informacij o aplikaciji

Informacije o aplikaciji se prikažejo z uporabo funkcije `ShowAbout`, ki sprejme podatke o aplikaciji kot argument. Ta funkcija prikaže informacije o aplikaciji, kot so avtorji, verzija in licenca.

```kotlin
ShowAbout()
```

Znotraj elements se nahajajo elementi, ki se uporabljajo znotraj datotek v tabs paketu in kot ime pove so to elementi, kar pa ni razvidno iz imena je pa, da se jih večinoma večkrat uporabi ali pa se samo enkrat uporabi ampak iterira, seveda s par izjem, ki so samo enojen element. V paketu imamo datoteke AddRestaurantMenuItem.kt, MenuItem.kt, RestaurantItem.kt, ShowRestaurants.kt, ShowUsers.kt in User.kt.

**AddRestaurantMenuItem.kt**

`AddRestaurantMenuItem.kt` je datoteka, ki vsebuje kodo za dodajanje novega elementa menija v restavracijo v aplikaciji. Ta komponenta omogoča uporabniku, da vnese podrobnosti o novem elementu menija in ga doda v meni restavracije.

Funkcija `AddRestaurantMenuItem`

Funkcija `AddRestaurantMenuItem` je kompozitna funkcija, ki ustvari pogled za dodajanje novega elementa menija. Ta funkcija sprejme objekt Menu, funkcijo `onUpdateMenu` in funkcijo `onDeleteMenu` kot argumente.

```kotlin
@Composable
fun AddRestaurantMenuItem(
    menu: Menu,
    onUpdateMenu: (Menu) -> Unit,
    onDeleteMenu: () -> Unit
)
```

Argument `menu` je objekt `Menu`, ki se dodaja ali posodablja. Funkcija `onUpdateMenu` se pokliče, ko se podrobnosti elementa menija posodobijo. Funkcija `onDeleteMenu` se pokliče, ko se klikne gumb za brisanje.

Izvleček in posodobitev lastnosti menija

Funkcija `AddRestaurantMenuItem` uporablja spremenljivo stanje za hranjenje lastnosti elementa menija. Te lastnosti se posodobijo, ko se spremenijo ustrezna besedilna polja.

```kotlin
// Izvleček lastnosti menija
var dish by remember { mutableStateOf(menu.dish) }
var category by remember { mutableStateOf(menu.category) }
var extras by remember { mutableStateOf(menu.extras.joinToString(", ")) }

// Posodobitev lastnosti menija, ko se spremenijo besedilna polja
DisposableEffect(menu) {
    onDispose {
        onUpdateMenu(menu.copy(dish = dish, category = category, extras = extras.split(", ").toMutableList()))
    }
}
```

Uporabniški vmesnik

Funkcija `AddRestaurantMenuItem` uporablja postavitev `Column` in `Row` za razporeditev elementov uporabniškega vmesnika. Vključuje besedilna polja za ime jedi, kategorijo in dodatke ter gumb za brisanje elementa menija.

```kotlin
Column(
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement = Arrangement.spacedBy(8.dp),
    modifier = Modifier
        .fillMaxWidth()
        .height(210.dp)
) {
    // ... koda za elemente uporabniškega vmesnika ...
}
```

**MenuItem.kt**

`MenuItem.kt` je datoteka, ki vsebuje kodo za prikazovanje in urejanje elementa menija v restavraciji v aplikaciji. Ta komponenta omogoča uporabniku, da ureja podrobnosti o elementu menija in ga posodobi ali izbriše.

Funkcija `MenuItem`

Funkcija `MenuItem` je kompozitna funkcija, ki ustvari pogled za element menija. Ta funkcija sprejme objekt `Menu`, funkcijo `onEditClick` in funkcijo `onDeleteClick` kot argumente.

```kotlin
@Composable
fun MenuItem(
    menu: Menu,
    onEditClick: (Menu) -> Unit,
    onDeleteClick: () -> Unit
)
```

Argument `menu` je objekt `Menu`, ki se ureja ali briše. Funkcija `onEditClick` se pokliče, ko se podrobnosti elementa menija posodobijo. Funkcija `onDeleteClick` se pokliče, ko se klikne gumb za brisanje.

Urejanje lastnosti menija

Funkcija `MenuItem` uporablja spremenljivo stanje za hranjenje urejenih lastnosti elementa menija. Te lastnosti se posodobijo, ko se spremenijo ustrezna besedilna polja.

```kotlin
var editedMenuDish by remember { mutableStateOf(menu.dish.replace("\n", "")) }
var editedMenuExtras by remember { mutableStateOf(menu.extras.joinToString(", ")) }
var editedMenuCategory by remember { mutableStateOf(menu.category) }

val editMenu = remember { mutableStateOf(false) }
```

Uporabniški vmesnik

Funkcija `MenuItem` isto kot pri AddRestaurantMenuItem uporablja postavitev `Row` in `Column` za razporeditev elementov uporabniškega vmesnika. Vključuje besedilna polja za urejanje imena jedi, dodatkov in kategorije, gumb za urejanje, gumb za brisanje in gumb za potrditev urejanja.

```kotlin
if (!editMenu.value) {
    // ... koda za prikazovanje polj ...
} else {
    // ... koda za urejanje polj ...
}
```

**RestaurantItem.kt**

`RestaurantItem.kt` je datoteka, ki vsebuje kodo za prikazovanje in urejanje restavracije v aplikaciji. Ta komponenta omogoča uporabniku, da ureja podrobnosti o restavraciji in jo posodobi ali izbriše.

Funkcija `RestaurantItem`

Funkcija `RestaurantItem` je kompozitna funkcija, ki ustvari pogled za restavracijo. Ta funkcija sprejme objekt `Restaurant`, funkcijo `onEditClick` in funkcijo `onDeleteClick` kot argumente.

```kotlin
@Composable
@Preview
fun RestaurantItem(
    refresh: MutableState<Boolean>,
    restaurantsTemp: MutableList<Restaurant>,
    restaurant: Restaurant,
    onEditClick: (Restaurant) -> Unit,
    onDeleteClick: () -> Unit
)
```

Argument `restaurant` je objekt `Restaurant`, ki se ureja ali briše. Funkcija `onEditClick` se pokliče, ko se podrobnosti restavracije posodobijo. Funkcija `onDeleteClick` se pokliče, ko se klikne gumb za brisanje.

Urejanje lastnosti restavracije

Funkcija `RestaurantItem` uporablja spremenljivo stanje za hranjenje urejenih lastnosti restavracije. Te lastnosti se posodobijo, ko se spremenijo ustrezna besedilna polja.

Uporabniški vmesnik

Funkcija `RestaurantItem` se isto kot prej uporablja postavitev `Row` in `Column` za razporeditev elementov uporabniškega vmesnika. Vključuje besedilna polja za urejanje imena, naslova, celotne cene, zemljepisne dolžine, zemljepisne širine, plačilne cene, telefonske številke in delovnega časa restavracije, gumb za urejanje, gumb za brisanje in gumb za potrditev urejanja.

if (!editRestaurant.value) {
    // ... koda za prikazovanje polj ...
} else {
    // ... koda za urejanje polj ...
}

**ShowRestaurants.kt**

`ShowRestaurants.kt` je datoteka, ki vsebuje kodo za prikazovanje restavracij v aplikaciji. Ta komponenta omogoča uporabniku, da pregleda seznam restavracij.

Funkcija `ShowRestaurants`

Funkcija `ShowRestaurants` je kompozitna funkcija, ki ustvari pogled za prikazovanje restavracij. Ta funkcija sprejme stanje seznama, seznam restavracij, stanje osvežitve in boolean vrednost za prikaz samo pridobljenih restavracij kot argumente.

```kotlin
@Composable
fun ShowRestaurants(
    state: LazyListState,
    restaurants: MutableList<Restaurant>,
    refresh: MutableState<Boolean>,
    showScrappedOnly: Boolean = false
)
```

Argument `state` je stanje seznama restavracij. Argument `restaurants` je seznam restavracij, ki se prikažejo. Argument `refresh` je stanje osvežitve, ki določa, ali se seznam restavracij osveži. Argument `showScrappedOnly` je boolean vrednost, ki določa, ali se prikažejo samo pridobljene restavracije.

Prikazovanje restavracij

Funkcija `ShowRestaurants` uporablja `LazyColumn` za prikazovanje restavracij. Vsaka restavracija se prikaže kot element `RestaurantItem`.

```kotlin
LazyColumn(
    Modifier
        .fillMaxSize()
        .padding(end = 12.dp),

    state
) {
    items(displayedRestaurants)  { restaurant ->
        RestaurantItem(
            refresh = refresh,
            restaurantsTemp = restaurants,
            restaurant = restaurant,
            onEditClick = { editedRestaurant ->
                // Find and update the edited restaurant
                val index = restaurants.indexOf(restaurant)
                if (index != -1) {
                    restaurants[index] = editedRestaurant

                    refresh.value = !refresh.value
                }
            },
            onDeleteClick = {
                restaurants.remove(restaurant)

                refresh.value = !refresh.value
            }
        )
    }
}
```

Vsaka restavracija se prikaže kot `RestaurantItem`, ki omogoča urejanje in brisanje restavracije. Ko se restavracija uredi ali izbriše, se seznam restavracij osveži.

**ShowUsers.kt**

`ShowUsers.kt` je datoteka, ki vsebuje kodo za prikazovanje uporabnikov v aplikaciji. Ta komponenta omogoča uporabniku, da pregleda seznam uporabnikov.

Funkcija `ShowUsers`

Funkcija `ShowUsers` je kompozitna funkcija, ki ustvari pogled za prikazovanje uporabnikov. Ta funkcija sprejme stanje seznama, seznam uporabnikov in stanje osvežitve kot argumente.

```kotlin
@Composable
fun ShowUsers(
    state: LazyListState,
    users: MutableList<User>,
    refresh: MutableState<Boolean>
)
```

Argument `state` je stanje seznama uporabnikov. Argument `users` je seznam uporabnikov, ki se prikažejo. Argument `refresh` je stanje osvežitve, ki določa, ali se seznam uporabnikov osveži.

Prikazovanje uporabnikov

Funkcija `ShowUsers` uporablja `LazyColumn` za prikazovanje uporabnikov. Vsak uporabnik se prikaže kot element `User`.

```kotlin
LazyColumn(
    Modifier
        .fillMaxSize()
        .padding(end = 12.dp),
    state
) {
    items(
        items = users
    )  { user ->
        User(
            refresh = refresh,
            usersTemp = users,
            user = user,
            onDeleteClick = {
                users.remove(user)
                refresh.value = !refresh.value
            }
        )
    }
}
```

Vsak uporabnik se prikaže kot `User`, ki omogoča brisanje uporabnika. Ko se uporabnik izbriše, se seznam uporabnikov osveži.

**User.kt**

`User.kt` je datoteka, ki vsebuje kodo za prikazovanje in urejanje uporabnika v aplikaciji. Ta komponenta omogoča uporabniku, da ureja podrobnosti o uporabniku in ga izbriše.

Funkcija `User`

Funkcija `User` je kompozitna funkcija, ki ustvari pogled za uporabnika. Ta funkcija sprejme objekt `User` in funkcijo `onDeleteClick` kot argumente.

```kotlin
@Composable
@Preview
fun User(
    refresh: MutableState<Boolean>,
    restaurantsTemp: MutableList<User>,
    user: User,
    onDeleteClick: () -> Unit
)
```

Argument `user` je objekt `User`, ki se izbriše. Funkcija `onDeleteClick` se pokliče, ko se klikne gumb za brisanje.

Prikazovanje podrobnosti uporabnika

Funkcija `User` isto kot pri prvih par primerih uporablja postavitev `Row` in `Column` za razporeditev elementov uporabniškega vmesnika. Vključuje besedilna polja za prikaz uporabniškega imena, imena, priimka, e-pošte in tipa uporabnika, ter gumb za brisanje.

```kotlin
Row(
    modifier = Modifier.fillMaxWidth()
) {
    // Display user fields
    Column(
        modifier = Modifier
            .weight(10f)
            .padding(16.dp)
    ) {
        Text(
            text = user.username,
            color = textColor,
            style = TextStyle(
                fontSize = 18.sp,
                fontWeight = FontWeight.Bold
            )
        )
        // ... more fields ...
    }
    // Delete button
    Column(
        modifier = Modifier
            .weight(1f)
            .align(Alignment.CenterVertically)
            .padding(0.dp, 0.dp, 16.dp, 0.dp)
    ) {
        IconButton(onClick = { onDeleteClick(); RemoveFromDatabase.removeUser(user)}) {
            Icon(
                imageVector = Icons.Default.Delete,
                contentDescription = null,
                tint = textColor
            )
        }
    }
    // ... more buttons ...
}
```

Imamo še zadnji paket, ki se nahaja izven elements paketa. Util paket je sestavljen iz "utility" oz. uporabnostnih datotek. To so objekti, ki vsebujejo ... insert here .... Znotraj nje najdemo datoteke CalculateUtil, DatabaseJsonToClass, GenerateUtil, HyperlinkUtil, PushToDatabase.kt (edina datoteka, ki ni objekt), RemoveFromDatabase in ValidityUtil. Kot iz imen že razberemo so datoteke tudi uporabljene za scraper, zato ta koda tukaj ne bo razložena.

**CalculateUtil**

`CalculateUtil.kt` je datoteka, ki vsebuje pomožno funkcijo za izračun višine. Ta funkcija se uporablja za dinamično prilagajanje višine elementov v uporabniškem vmesniku glede na število elementov, ki jih je treba prikazati.

Funkcija `calculateHeight` sprejme dva celoštevilska argumenta, `size` in `multiplyBy`, in vrne njun produkt.

```kotlin
fun calculateHeight(size: Int, multiplyBy: Int): Int {
    return size * multiplyBy
}
```

Argument `size` predstavlja število elementov, ki jih je treba prikazati, argument `multiplyBy` pa predstavlja višino posameznega elementa. Produkt teh dveh argumentov je skupna višina vseh elementov.

**GenerateUtil**

`GenerateUtil.kt` je datoteka, ki vsebuje pomožne funkcije za generiranje naključnih restavracij, delovnih časov, telefonskih številk in menijev.

Funkcija `generateRandomRestaurants` generira seznam naključnih restavracij. Vsaka restavracija ima naključno ime, naslov, ceno, telefonsko številko, delovni čas, zemljepisno širino in dolžino ter seznam menijev.

```kotlin
fun generateRandomRestaurants(count: Int, menuPerRestaurant: Int, minPrice: Float, maxPrice: Float, latitude: Double, longitude: Double, radius: Double): List<Restaurant>
```

Funkcija `generateRandomWorkingTimes` generira seznam naključnih delovnih časov za vsak dan v tednu.

```kotlin
fun generateRandomWorkingTimes(): List<WorkingTime>
```

Funkcija `generateRandomTime` generira naključen čas v formatu `HH:mm`.

```kotlin
fun generateRandomTime(): String
```

Funkcija `generateRandomSlovenianPhoneNumber` generira naključno slovensko telefonsko številko.

```kotlin
fun generateRandomSlovenianPhoneNumber(): String
```

Funkcija `generateRandomMenus` generira seznam naključnih menijev za vsako restavracijo.

```kotlin
fun generateRandomMenus(count: Int): List<Menu>
```

**HyperlinkUtil**

`HyperlinkUtil.kt` je datoteka, ki vsebuje pomožno funkcijo za odpiranje hiperpovezav v privzetem brskalniku. Ta funkcija se uporablja za odpiranje povezav do spletnih strani, e-poštnih sporočil in drugih virov. Originalna koda in dokumentacija je [tukaj](https://gist.github.com/stevdza-san/ff9dbec0e072d8090e1e6d16e6b73c91), razlaga kako implementirati v svojo kodo pa [tukaj](https://www.youtube.com/watch?v=-fouArUd56I&ab_channel=Stevdza-San).

**ValidityUtil**

ValidityUtil.kt je datoteka, ki vsebuje pomožne funkcije za preverjanje veljavnosti telefonskih številk in delovnih ur.

Funkcija `isValidPhoneNumber` preverja, ali je dana telefonska številka veljavna. Ta funkcija sprejme telefonsko številko kot niz in vrne `true`, če je telefonska številka veljavna, in `false`, če ni.

```kotlin
fun isValidPhoneNumber(phoneNumber: String): Boolean
```

Telefonska številka je veljavna, če ustreza določenemu regularnemu izrazu. Ta regularni izraz ustreza formatom telefonskih številk, ki se uporabljajo v Sloveniji.

Funkcija `isValidWorkingHours` preverja, ali so dane delovne ure veljavne. Ta funkcija sprejme delovne ure kot niz in vrne `true`, če so delovne ure veljavne, in `false`, če niso.

```kotlin
fun isValidWorkingHours(workingHours: String): Boolean
```

Delovne ure so veljavne, če ustrezajo določenemu regularnemu izrazu. Ta regularni izraz ustreza formatu delovnih ur, ki se uporablja v Sloveniji.

# OKHttp

Povezavo s podatkovno bazo smo delali preko knjižncie OKHttp. Lokalno lahko zaženem zaledni del naloge, več o tem piše v dokumentaciji pri Spletnem Programiranju. Za delanje z bazo imamo sledeče razrede:
* DatabaseJsonToClass
* PushToDatabase
* RemoveFromDatabase

## PushToDatabase [DD-239](https://kompajler.atlassian.net/browse/DD-239) [DD-240](https://kompajler.atlassian.net/browse/DD-240) [DD-249](https://kompajler.atlassian.net/browse/DD-249) [DD-241](https://kompajler.atlassian.net/browse/DD-241)

Je sestavljen iz dveh delov. V prvem delu, ki je spodaj, imamo zapisane vse razrede i jih najdemo v bazi, za tem imamo funkcijo Auth ki nas prijavi v bazo.

```kt
data class RestaurantDb(
    val name: String,
    val address: String,
    val mealPrice: String,
    val mealSurcharge: String,
    val workingHours: List<WorkingHour>,
    val ownerId: String,
    val location: Location,
    val tags: List<String>
)

data class WorkingHour(
    val day: String,
    val open: String,
    val close: String
)

data class LoginResponse(
    val token: String
)

data class Location(
    val type: String,
    val coordinates: List<String>
)

data class MenuDb(
    val dish: String,
    val sideDishes: List<String>,
    val restaurantId: String,
    val tag: String,
)

data class Tag(
    val tagId: String
)

data class UpdateUserDB(
    val id: String
)
object Auth {
    var cookie: String = ""

    fun login(username: String, password: String) { // login funkcija pošlje request z geslom in imenom, da dobimo povezavo z bazo
        val loginRequestBody = FormBody.Builder()
            .add("username", username)
            .add("password", password)
            .build()

        val loginRequest = Request.Builder() // pošljemo zahtevo za prijavo 
            .url("http://127.0.0.1:3001/users/login")
            .post(loginRequestBody)
            .header("Content-Type", "application/x-www-form-urlencoded")
            .header("Accept", "application/json")
            .build()

        val client = OkHttpClient()
        client.newCall(loginRequest).execute().use { response -> // ko pošljemo zahtevo, si v cookie shranimo odgovor, ta cookie bomo vedno pišiljali v zahtevi, ker je tako implementiran zaledni del in to moramo
            if (!response.isSuccessful) throw IOException("Unexpected code $response")

            val responseBody = response.body!!.string()
            println("Login response body: $responseBody")
            val loginResponse = Gson().fromJson(responseBody, LoginResponse::class.java)
            //token = loginResponse.token
            cookie = response.headers["Set-Cookie"].toString()
        }
    }
}
```

Vsi objekti delujejo po istem principu kot funkcija spodaj
```kt
object PushToDatabase {
    fun approveUser(user: User) {
        if (user.pendingApproval == "false") {
            println("User is already approved.")
            return
        }
        Auth.login("Sluzek", "1234")

        val userDb = UpdateUserDB(
            id = user.id
        )

        val JSON = "application/json".toMediaType()
        val gson = GsonBuilder().create()
        val json = gson.toJson(userDb)

        val body = json.toRequestBody(JSON)

        val request = Request.Builder()
            .url("http://localhost:3001/users/approveRestaurantOwner/${user.id}")
            .put(body)
            .addHeader("Cookie", Auth.cookie)
            .build()

        val client = OkHttpClient()
        client.newCall(request).execute().use { response ->
            if (!response.isSuccessful) throw Exception("Unexpected code $response")
            val responseBody = response.body!!.string()
            println("Response body: " + responseBody)

            user.pendingApproval = "false"
        }
    }
```
Najprej pošljemo zahtevo za loginm nazaj dobimo cookie, ki ga bomo morali poslati zraven zahteve v glavi
```kt
        val request = Request.Builder()
            .url("http://localhost:3001/users/approveRestaurantOwner/${user.id}")
            .put(body)
            .addHeader("Cookie", Auth.cookie)
            .build()
```

## DatabaseJsonToClass [DD-238](https://kompajler.atlassian.net/browse/DD-238) [DD-254](https://kompajler.atlassian.net/browse/DD-254)

Tukaj pretvorimo json niz, ki ga dobimo kot odgovor na zahtevo v bazo, v razred za vmesnik.

```kt
object DatabaseJsonToClass {
    fun JsonToRestaurantClass(JsonString: String) {
        val jsonObject = JsonParser.parseString(JsonString).asJsonObject
        val fieldNames = jsonObject.keySet()

        var restaurant = Restaurant()

        fieldNames.forEach { fieldName ->
            val fieldValue = jsonObject.get(fieldName)

            if (fieldName == "name") {
                restaurant.name = fieldValue.asString
            }
            if (fieldName == "owner") {
                restaurant.ownerId = fieldValue.asString
            }
            if (fieldName == "mealPrice") {
                restaurant.fullPrice = fieldValue.asString
            }
            if (fieldName == "mealSurcharge") {
                restaurant.payPrice = fieldValue.asString
            }
            if (fieldName == "location") {
                val locationObject = fieldValue.asJsonObject
                val coordinatesArray = locationObject.get("coordinates").asJsonArray
                val longitude = coordinatesArray.get(0).asDouble
                val latitude = coordinatesArray.get(1).asDouble
                restaurant.longitude = longitude.toString()
                restaurant.latitude = latitude.toString()
            }
            if (fieldName == "address") {
                restaurant.address = fieldValue.asString
            }
            if (fieldName == "workingHours" && fieldValue.isJsonArray) {
                val workingHoursArray = fieldValue.asJsonArray
                workingHoursArray.forEach { workingHourElement ->
                    val workingHourObject = workingHourElement.asJsonObject
                    val day = workingHourObject.get("day").asString
                    val open = workingHourObject.get("open").asString
                    val close = workingHourObject.get("close").asString

                    if (open == "Zaprto" || close == "Zaprto") {
                        restaurant.workingTimes.add("$day : Zaprto")
                    }
                    else {
                        restaurant.workingTimes.add("$day : $open - $close")
                    }
                }
            }
            if (fieldName == "_id") {
                restaurant.id = fieldValue.asString
            }
        }
        restaurant.isInDatabase = true
        restaurant.scrapped = false
        restaurant.edited = false

        val existingRestaurant = RestaurantList.restaurants.find { it.id == restaurant.id }

        if (existingRestaurant == null) {
            RestaurantList.add(restaurant)
        } 
    }
...
```
Zgoraj je primer za pretvorbo restavracije, vsi ostali sledijo istemu zgledu

## RemoveFromDatabase [DD-266](https://kompajler.atlassian.net/browse/DD-266) [DD-242](https://kompajler.atlassian.net/browse/DD-242)

Brisanje iz baze je ptobono, le da namesto POST pošljemo DELETE zahtevo, še vedno moramo zraven pošiljati piškotek

```kt
object RemoveFromDatabase {
    fun removeUser(user: User) {
        Auth.login("username", "password") 

        val client = OkHttpClient()

        val request = Request.Builder()
            .url("http://localhost:3001/users/${user.id}")
            .delete() // razlika je tukaj
            .addHeader("Cookie", Auth.cookie)
            .build()

        client.newCall(request).execute().use { response ->
            if (!response.isSuccessful) throw Exception("Unexpected code $response")

            println("Response body: " + response.body!!.string())
        }
        if (UserList.users.contains(user)) {
            UserList.users.remove(user) // odstranimo ga tudi iz seznama uporabnikov, zato da je prikaz v vmesniku pravilen
        }
    }
...
```



