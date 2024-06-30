## Razvojno okolje

Za razvojno okolje je potrebno uporabiti [Jetpack IDEA](https://www.jetbrains.com/idea/download/?section=windows). Gre za IDE podjetja JetBrains, ki razvijalcem omogoča lažje in hitrejše ustvarjanje programske opreme.

## Navodila za namestitev vmesnika

1. Kloniramo repozitorij in ga odpremo v okolju jetpack compose. 

2. Pomaknemo se v Database_Interface, ki se nahaja znotraj DD_PPJ_NALOGA02 mape kjer imamo Main.kt, preko katerega bomo zaganjali naš vmesnik. 

3. Preden vse skupaj zaženemo moramo v env datoteki še spremeniti uporabniško ime in geslo na administratorsko, drugače baze ne moremo spreminjati. 

4. Preden zaženemo program moramo še zagnati zaledni del, da sploh lahko dostopamo do željenih podatkov. Navodila za zagon zalednega dela se nahajajo tukaj: [Spletno programiranje ‐ Navodila za namestitev in prijavo v sistem](https://github.com/aljosaferi/DD-Dokumentacija/wiki/Spletno-programiranje-%E2%80%90-Navodila-za-namestitev-in-prijavo-v-sistem).

5. Z vsem tem lahko sedaj zaženemo aplikacijo in dostopamo do podatkovne baze preko vmesnika.

## Opozorilo

Zagon vmesnika je pogojen z delovanjem zalednega dela sistema, kar pomeni, da je potrebna tudi povezava s podatkovno bazo. Ker smo za podatkovno bazo izbrali [MongoDB](https://www.mongodb.com/), je povezava dovoljena le tistim osebam, čigar IP naslovi so dodani pod seznam dovoljenih uporabnikov.