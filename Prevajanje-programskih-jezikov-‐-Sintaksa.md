Za lažje pisanje jezika bo tukaj definirana vsa potrebna sintaksa. Če je program napisan v skladu s temi navodili, potem se bo geoJson pravilno ustvaril, v nasprotnem primeru bo program javil napako

## Sintaksa in konstrukti

### Realno število 

```sh
1.0 
46.43131231 
```

### Niz
 
```sh
“Jan”
“Nikola”
“Restavracija Zlati Lev”
``` 
 

### Koordinate 

Koordinate se v jeziku uporabljajo za upodabljanje točk na zemljevidu. Uporabljamo jih, ko definiramo oglišča restavracij, ceste, markerje... Koordinata 
X predstavlja longtitudo, koordinata Y pa latitudo.

`(X, Y)` 

Kot X ali Y lahko uporabimo tudi izraz, ki se ovrednoti pred izrisom: 

`(3^3 , 5+3)`

 
 
### Bloki 

V jeziku se srečamo z različnimi bloki, ki predstavljajo mesto, restavracije in dostavne poti. 
Prvi je block city. Mesto ima poljubno število restavracij. 

```sh
city primer { 
   Notranjost 
}
```
            	 
Naslednji je block restaurant. V njem hranimo ime restavracije, obliko (kot poligon), marker in opcionalno tudi ceste, ki predstavljajo dostavne poti restavracije. 
 
```sh
restaurant zlatiLev { 
   name: “Zlati Lev” 
   shape: { 
        Oblika predstavljena z koordinatami 
   }  
   marker: point[ ( X , Y ) ] 
   routes: { 
       Ceste predstavljene z linijami in bend-i	 
   }  	 
}
```

Kot smo videli ima sam blokrestaurant tudi block shape, katerega vsebina so koordinate ločene s podpičji. Če oblika restavracij nima vsaj 3-eh koordinat (oglišč) prevajalnik javi napako. 

```sh
shape: { 
        (15.640940930917878 , 46.55810326394567); 
	(15.640757235474837 , 46.55810266530884); 
	(15.640768553203827 , 46.55798593096608); 
   } 
```
 
Drugi blok, ki se pojavi znotraj restavracije je block routes. Poti lahko podamo ime in obliko, ki jo sestavljajo z podpičjem ločene linije in ukrivljene linije. 

```sh
routes: { 
name: "Dostave Zlatega leva 1" 
	shape: { 
    		line[(X , Y), (X , Y)]; 
    		line[(X , Y), (X , Y)]; 
    		line[(X , Y), (X , Y)]; 
    		bend[(X , Y), (X , Y), -45]; 
	}
}
```
 
 
### Ukazi 

V jeziku se pojavi več ukazov s katerimi rišemo na zemljevid. To so ukazi: 

### Point 

Ukaz point uporabljamo za izris markerja. Za lokacijo markerja pa uporabimo koordinato. 
`point[ (X,  Y) ]`

Ko se ukaz pretvori v geoJson zgleda tako: 
```sh
{
   "type": "Feature",
   "properties": {
      "name": "Marker"
   },
   "geometry": {
      "type": "Point",
      "coordinates":
         [
           15.617254
           46.523978
         ]
   }
},
```

### Line
 
Ukaz z katerim rišemo črto smo imenovali line. Ima naslednjo obliko: 
`line[(X , Y), (X, Y)]`

Ukaz se pretvori v geoJson tako: 

```sh
{
   "type": "Feature",
   "properties": {
      "name": "Dostava Zlatega Leva 1"
   },
   "geometry": {
      "coordinates": [
         [
           15.6172541
           46.5239785
         ],
         [
           15.6172562
           46.5231252
         ]
      ],
      "type": "LineString"
   }
},
```

### Bend 

Ukaz z katerim rišemo črto, ki je upognjena imenujemo bend. Ukaz je sestavljen iz dveh koordinat, ki predstavljata končni ogljišči črte, zadnji parameter pa predstavlja kot. Če je kot nastavljen na nič, se izriše ravna črta. Ko je kot pozitiven je krivulja nagnjena v levo, negativni pa da je v desno. 
`bend[ (X , Y), (X , Y), 45)]`

Preslikava v GeoJSON:  
```sh
{
   "geometry": {
      "coordinates": [
         [
           15.61725416345
           46.52397852355
         ],
         [
           15.61725629567
           46.52312521247
         ],
         [
           15.61725412352
           46.52397852133
         ],
         [
           15.61725621235
           46.52312522355
         ]
      ],
      "type": "LineString"
   },
}
```