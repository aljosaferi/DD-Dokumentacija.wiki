# Microsoft Azure

Glavni namen predmeta Sistemska administracija je bil vzpostavitev naše rešitve pri predmetu Spletno programiranje, na [Microsoft Azure](https://azure.microsoft.com/en-us) strežniku. Nastalo spletno stran smo v prvem koraku preko Docker datotek namestili na spletni strežnik, v okviru druge naloge pa smo vzpostavili stalno integracijo in stalno dostavo (ang. CI/CD, Continuous integration and delivery). Opis in dokumentacijo rešitve je mogoče prebrati v nadaljevanju.

# 1. Projektna naloga Azure

## Docker datoteke [DD-72](https://kompajler.atlassian.net/browse/DD-72)

Za prenos rešitve na spletni strežnik smo potrebovali 2 docker datoteki. Prva docker datoteka se je imenovala Dockerfile.prod, bila je namenjena zaganjanju čelnega dela naše aplikacije, medtem ko se je druga datoteka imenovala Dockerfile in je bila namenjena zalednemu delu. Poleg docker datotek pa smo potrebovali tudi docker-compose.yml datoteko, v kateri so bile napisane nastavitve za kontejnerje, slike in vrata obeh docker datotek.

### Docker datoteka za čelni del

Docker datoteka je zgrajena iz dveh faz. Prva faza je namenjena gradnji slike.

```
FROM node:alpine AS builder
ENV NODE_ENV=development

# Add a work directory
WORKDIR /app

# Cache and Install dependencies
COPY package.json .
COPY package-lock.json .
RUN npm install

RUN npm install --save-dev @types/lodash

# Copy app files
COPY . .

COPY nginx.conf .

# Build the app
RUN npm run build

```
V tem delu kode se zgodi sledeče:

* `node:alpine` je osnovna slika, temelji na Alpine Linux in vključuje Node.js
* `NODE_ENV` je okoljska spremenljivka, v njej nastavimo tip na razvojni način, to je pomembno, saj v kolikor ta korak izpustimo priprava slike preskoči nalaganje vseh odvisnosti iz datoteke package-lock.json in package.json, kar privede do napake
* `WORKDIR /app` pomeni, da bodo vsi sledeči ukazi zagnani v direktoriju imenovanem app
* v naslednjem koraku kopiramo `package-lock.json in package.json`, v katerih so zapisane odvisnosti, sledi npm install ki naloži odvisnosti
* `RUN npm install --save-dev @types/lodash` naloži dodatne odvisnosti,
* `COPY . .` kopira vse datoteke iz lokalnega imenika v kontejner,
* `npm run build` izdela aplikacijo

Drugi del aplikacije je namenjen kopiranju zgrajenih datotek na Nginx strežnik, kar omogoča učinkovitejše in manjše končne slike
```
# Bundle static assets with nginx
FROM nginx:1.21.0-alpine as production
ENV NODE_ENV production

# Copy built assets from builder
COPY --from=builder /app/build /usr/share/nginx/html

# Add your nginx.conf
COPY --from=builder /app/nginx.conf /etc/nginx/conf.d/default.conf

# Expose port
EXPOSE 3000

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```
* `nginx:1.21.0-alpine` je osnovna slika Nginx, ki temelji na Alpine Linux,
* `NODE_ENV=production` nastavi okoljski spremenljivko na produkcijski način.
* ukaz `COPY --from=builder` se uporabi za kopiranje zgrajenih datotek iz prve faze v nginx strežnik
* v naslednjem koraku kopiramo konfiguracijsko datoteko Nginx iz prvefaze 
* `EXPOSE 3000` odpre vrata 3000 za dostop do čelnega dela aplikacije
* `CMD ["nginx", "-g", "daemon off;"]` zažene Nginx strežnik v ospredju 

Datoteka za konfiguracijo nginx strežnika se imenuje `nginx.conf` in izgleda tako:
```
server {
  listen 3000;

  location / {
    root /usr/share/nginx/html/;
    include /etc/nginx/mime.types;
    try_files $uri $uri/ /index.html;
  }
}
```
Specificiramo vrata na katerih deluje in lokacijo datotek
### Povzetek Docker datoteke za čelni del

Dockerfile uporablja večstopenjsko gradnjo, kjer se v prvi fazi (builder) pripravi aplikacija, v drugi fazi (production) pa se zgrajene datoteke kopirajo v Nginx strežnik za strežbo. To omogoča učinkovitejše in manjše končne slike, saj se v produkcijsko sliko vključijo samo potrebni artefakti.

### Docker datoteka za zaledni del

```
FROM node:16.6-alpine

#Za delovni direktorij nastavimo /app/backend
WORKDIR /app/backend

#Kopiramo package.json in package-lock.json
COPY package*.json ./
#Naložimo odvisnosti(module)
RUN npm install
#Kopiramo preostale datoteke
COPY . .

#Povemo na katerem portu aplikacija komunicira
EXPOSE 3001

#Zaženemo backend
CMD ["npm", "start"]
```
Docker datoteka za zaledni del je preprostejša
* v prvem koraku specificiramo osnovno sliko kot `node:16.6-alpine`
* `WORKDIR /app/backend` nastavi delovni direktorij na /app/backend
* `COPY package*.json ./` kopira package.json in package-lock.json z vsemi odvisnostimi
* z ukazom `RUN npm install`˛naložimo odvisnosti
* kopiramo preostale datoteke v direktoriju `COPY . .`
* `EXPOSE 3001` nastavi vrata zalednega dela na 3001
* ukaz `CMD ["npm", "start"]` zažene zaledni del

### Povzetek Docker datotke za zaledni del

Ta Dockerfile zagotavlja, da bo backend aplikacija pravilno konfigurirana in pripravljena za zagon z vsemi potrebnimi odvisnostmi.

### Datoteka docker-compose.prod.yml

```
version: "3.8"

services:
  backend:
    container_name: backend-prod-c
    build: ./backend
    image: backend-prod-i
    ports:
      - '3001:3001'

  frontend:
    container_name: frontend-prod-c
    image: frontend-prod-i
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    ports:
      - '3000:3000' 
```
* najprej določimo verzijo, v našem primeru je to `3.8`
* `services:` definira storitve, ki jih bo Docker compose upravljal
* `backend`
    - `container_name:` Določa ime kontejnerja kot backend-prod-c,
    - `build:` Določa gradnjo kontejnerja iz lokalnega imenika `./backend` z uporabo privzetega Dockerfile,
    - `image:` Določa ime slike za zaledni del kot `backend-prod-i`,
    - `ports:` Povezuje vrata 3001 na gostitelju z vrati 3001 v kontejnerju,
* `frontend`
    - `container_name:` Določa ime kontejnerja kot `frontend-prod-c`,
    - `build:` Določa gradnjo kontejnerja iz lokalnega imenika `./frontend` z uporabo določenega Dockerfile,
    - `image:` Določa ime slike za čelni del kot `frontend-prod-i`,
    - `ports:` Povezuje vrata 3000 na gostitelju z vrati 3000 v kontejnerju,

### Povzetek docker-compose.prod.yml datoteke

Ta konfiguracija omogoča Docker Compose, da ustvari in zažene oba kontejnerja (backend in frontend) ter pravilno poveže njihova vrata z vrati na gostitelju.

## 2. projektna naloga Azure

2 projektna naloga 