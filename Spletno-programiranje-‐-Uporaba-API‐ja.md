# REST API storitev

Spletna storitev teče na naslovu http://13.95.23.193:3001. Ta storitev omogoča dostop do različnih funkcionalnosti preko **API klicev**. Spodaj je seznam **dostopnih končnih točk** (endpoints), ki jih lahko uporabite za interakcijo s storitvijo. Za vsako končno točko je navedena metoda, pot, ali je potrebna prijava in kratek opis.

## Uporabniki

| **Metoda**    | **Pot**                                | **Potrebna prijava?** | **Moram biti admin?** | **Opis**                  |
| :-----------: | :------------------------------------- | :---------------: | :---------------: | :-------------------------------- |
| GET           | /users`/`                              |        ❌         |        ❌        | Vrne polje vseh uporabnikov       |
| GET           | /users`/logout`                        |        ❌         |        ❌        | Izpiše uporabnika, če je prijavljen|
| GET           | /users`/:id   `                        |        ❌         |        ❌        | Vrne specifičnega uporabnika     |
| POST          | /users`/`                              |        ❔          |         ❔        | Ustvari uporabnika. Če ustvarimo uporabnika tipa 'admin' moramo biti prijavljeni kot uporabnik tipa **'admin'** |
| POST          | /users`/login`                         |        ❌         |        ❔         | Prijavi uporabnika. Vrne uporabnika in JWT žeton kot piškotek (**token**)     |
| PUT           | /users`/approveRestaurantOwner/:id`    |        ✅         |        ✅        | Potrdi uporabnika (lastnika restavracije), ki čaka na potrditev. To lahko storijo le prijavljeni uporabniki, ki so tipa **'admin'**     |
| PUT           | /users`/:id`                           |        ✅         |        ❔         | Spremeni danega uporabnika s podatki podanimi v telesu zahteve. Vsak uporabnik lahko spreminja svoj račun, administratorji pa lahko spreminjajo vse račune       |
| DELETE        | /users`/:id`                           |        ✅         |        ❔         | Izbriše danega uporabnika. Vsak uporabnik lahko izbriše svoj račun, administratorji pa lahko izbrišejo vse račune     |

## Restavracije

| **Metoda**    | **Pot**                                | **Potrebna prijava?** | **Moram biti lastnik restavracije / admin?** | **Opis**                  |
| :-----------: | :------------------------------------- | :---------------: | :---------------: | :-------------------------------- |
| GET           | /restaurants`/`                              |        ❌         |        ❌        | Vrne polje vseh restavracij       |
| GET           | /restaurants`/near`                          |        ❌         |        ❌        | Vrne polje vseh restavracij v bližini točke. Kot poizvedbene parametre podamo **longtitudo** (lon) in **latitudo** (lat) ter **oddaljenost** (distance) |
| GET           | /restaurants`/from/:id   `                        |        ❌         |        ❌        | Vrne polje vseh restavracij katerih lastnik je uporabnik z tem id-jem     |
| GET           | /restaurants`/:id   `                        |        ❌         |        ❌        | Vrne specifično restavracijo    |
| POST          | /restaurants`/`                              |        ✅         |         ✅        | Ustvari restavracijo.   |
| POST          | /restaurants`/:id/rate`                         |        ✅         |        ❌         | Oceni restavracijo z oceno 1-5, ki jo podamo kot poizvedbeni parameter **score**     |
| PUT           | /restaurants`/approveRestaurantOwner/:id`    |        ✅         |        ✅        | Potrdi uporabnika (lastnika restavracije), ki čaka na potrditev. To lahko storijo le prijavljeni uporabniki, ki so tipa **'admin'**     |
| PUT           | /restaurants`/:id`                           |        ✅         |        ✅         | Spremeni dano restavracijo s podatki podanimi v telesu zahteve. Vsak lastnik restavracije lahko spreminja svoje restavracije, administratorji pa lahko spreminjajo vse restavracije       |
| DELETE        | /restaurants`/:id`                           |        ✅         |        ✅         | Izbriše dano restavracijo. Vsak uporabnik lahko izbriše svojo restavracijo, administratorji pa lahko izbrišejo vse restavracije     |

## Meniji

| **Metoda**    | **Pot**                                | **Potrebna prijava?** | **Moram biti lastnik restavracije / admin?** | **Opis**                  |
| :-----------: | :------------------------------------- | :---------------: | :---------------: | :-------------------------------- |
| GET           | /menus`/`                              |        ❌         |        ❌        | Vrne polje vseh menijev   |
| GET           | /menus`/:id`                           |        ❌         |        ❌        | Vrne specifični meni   |
| POST          | /menus`/`                              |        ✅         |         ✅        | Ustvari meni za restavracijo   |
| PUT           | /menus`/:id`                           |        ✅         |        ✅         | Spremeni dan meni s podatki podanimi v telesu zahteve. Vsak lastnik restavracije lahko spreminja menije svojih restavracij, administratorji pa lahko spreminjajo vse menije       |
| DELETE        | /menus`/:id`                           |        ✅         |        ✅         | Izbriše dan meni. Vsak uporabnik lahko izbriše menije svojih restavracij, administratorji pa lahko izbrišejo vse menije     |

