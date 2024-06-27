## Node.js

Preden začnemo z namestitvijo lokalne spletne aplikacije, moramo imeti na računalniku nameščen Node.js. V kolikor ga še nimate, ga lahko [prenesete iz uradne spletne strani](https://nodejs.org/en).

## Razvojno okolje

Za zagon aplikacije priporočamo uporabo [Visual Studio Code](https://code.visualstudio.com/download). Gre za brezplačen urejevalnik kode, ki ga podpira Microsoft.

## Namestitev

Iz [repozitorija](https://github.com/aljosaferi/DD-Spletno_Programiranje/tree/develop-frontend) prenesemo projekt, bodisi kot ZIP, ali pa s kloniranjem repozitorija. Projekt odpremo v Visual Studio Code, preko katerega bomo zaganjali našo aplikacijo. Sledijo naslednji koraki:

1. Odpremo 2 terminalni okni, to lahko v VS storimo, če v zgornji vrstici pritisnemo terminal > new terminal. Alternativno lahko odpremo 2 terminalna okna, če po pritisku na Windows tipko vpišemo `cmd` in se pomaknemo v direktorij z rešitvijo. Terminala bomo uporabljali za zagon zalednega in čelnega dela aplikacije

2. V prvem terminalnem oknu se z ukazom `cd backend` pomaknemo v zaledni del

3. V zalednem delu delu najprej poženemo ukaz `npm install`, kar bo namestilo vse potrebne pakete

4. Ko se paketi namestijo, lahko zaženemo naš zaledni del. To storimo z ukazom `npm start`

5. V drugem terminalnem oknu se z ukazom `cd frontend` pomaknemo v čelni del

6. V terminalu z ukazom `npm install` namestimo vse pakete, ki jih bo potreboval naš čelni del

7. Ko pride namestitev do konca, lahko poženemo spletno storitev z ukazom `npm start`

Uporabnik ima omejen dostop do spletne strani, saj je za lokalno povezavo z bazo potrebno obvestiti administratorja, da uporabniku omogoči dostop, v nasprotnem primeru pride do napake.

## Dostop do spletne strani

Ko smo končali z namestitvijo in zagonom, lahko do spletne strani dostopamo preko spletnega brskanika, na naslovu "http://localhost:3000/".
