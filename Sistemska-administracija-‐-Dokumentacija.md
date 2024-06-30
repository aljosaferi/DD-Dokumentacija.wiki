# Microsoft Azure

Glavni namen predmeta Sistemska administracija je bil vzpostavitev naše rešitve pri predmetu Spletno programiranje, na [Microsoft Azure](https://azure.microsoft.com/en-us) strežniku. Nastalo spletno stran smo v prvem koraku preko Docker datotek namestili na spletni strežnik, v okviru druge naloge pa smo vzpostavili stalno integracijo in stalno dostavo (ang. CI/CD, Continuous integration and delivery). Opis in dokumentacijo rešitve je mogoče prebrati v nadaljevanju.

# 1. Projektna naloga Azure

## Docker datoteke [DD-72](https://kompajler.atlassian.net/browse/DD-72)

Za prenos rešitve na spletni strežnik smo potrebovali 2 docker datoteki. Prva docker datoteka se je imenovala Dockerfile.prod, bila je namenjena zaganjanju čelnega dela naše aplikacije, medtem ko se je druga datoteka imenovala Dockerfile in je bila namenjena zalednemu delu. Poleg docker datotek pa smo potrebovali tudi docker-compose.yml datoteko, v kateri so bile napisane nastavitve za kontejnerje, slike in vrata obeh docker datotek.

### Docker datoteka za čelni del

Docker datoteka je zgrajena iz dveh faz. Prva faza je namenjena gradnji slike.

```yml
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
```yml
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
```yml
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

```yml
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

### Povzetek Docker datoteke za zaledni del

Ta Dockerfile zagotavlja, da bo backend aplikacija pravilno konfigurirana in pripravljena za zagon z vsemi potrebnimi odvisnostmi.

### Datoteka docker-compose.prod.yml

```yml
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

2 projektna naloga je namenjena vzpostavitvi CI/CD ali neprekinjena integracija in neprekinjena dostava (angl. continuous integration and development). V ta namen se naloga deli na 2 večju poglavji, dodajanje github actions workflow-a in vzpostavljanje webhooka na Azure strežniku.

## [Github actions workflow](https://kompajler.atlassian.net/browse/DD-147)

V naš repozitorij smo dodali github action, ki pošlje prijavo v [Dockerhub](https://hub.docker.com/), zgradi in vanj naloži Docker slike, ter na koncu še pošlje webhook na strežnik.

```yml
name: Deploy

on:
  pull_request:
    types: [closed]
    branches:
      - Develop

jobs:
  deploy:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push backend-prod
        id: backend
        uses: docker/build-push-action@v5
        with:
          push: true
          context: backend
          file: backend/Dockerfile
          tags: aljosaferi/sistemska_administracija:backend-prod

      - name: Checkout frontend code
        uses: actions/checkout@v4

      - name: Build and push frontend-prod
        id: frontend
        uses: docker/build-push-action@v5
        with:
          push: true
          context: frontend
          file: frontend/Dockerfile.prod
          tags: aljosaferi/sistemska_administracija:frontend-prod

      - name: Trigger Webhook on Success
        if: steps.backend.outcome == 'success' && steps.frontend.outcome == 'success'
        run: |
          curl -X POST http://13.95.23.193:5000/webhook \
          -H "Content-Type: application/json" \
          -d '{"secret": "${{ secrets.WEBHOOK_SECRET }}"}'
```
Skripta je sestavljena iz 3 glavnih delov
```yml
on:
  pull_request:
    types: [closed]
    branches:
      - Develop
```
V tem delu specificiramo kdaj se naj izvede, v našem primeru je to ko izvedemo pull request na vejo Develop.

```yml
- name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
```
* `name:` je ime za del workflowa, povem da uporablja `docker/login-action@v3`
* `username` in `password` sta geslo in uporabniško ime uporabniščega računa na Docker hub, preko katerega nalagamo in prenašamo Docker slike na strežnik, vzpostavljena sta s pomočjo `github secrets`
```yml
 - name: Build and push backend-prod
        id: backend
        uses: docker/build-push-action@v5
        with:
          push: true
          context: backend
          file: backend/Dockerfile
          tags: aljosaferi/sistemska_administracija:backend-prod
```
V tem koraku se zgodi sledeče
* uporablja `docker/build-push-action@v5`,
* `push` pove naj se slika potisne na Docker Hub Container Registry,
* `backend` določa kontekst gradnje, ki je imenik backend. To pomeni, da se bodo vse datoteke in podimeniki v tem imeniku uporabili za gradnjo Docker slike,
* `file: backend/Dockerfile` določa pot do Dockerfile, ki se bo uporabil za gradnjo slike. V tem primeru je to `backend/Dockerfile`,
* `tags` določi značko, preko katere bomo sliko lahko prepoznali

```yml
      - name: Build and push frontend-prod
        id: frontend
        uses: docker/build-push-action@v5
        with:
          push: true
          context: frontend
          file: frontend/Dockerfile.prod
          tags: aljosaferi/sistemska_administracija:frontend-prod
```
* ta del je popolnoma enak kot del za backend, le da so drugačna imena
```yml
      - name: Trigger Webhook on Success
        if: steps.backend.outcome == 'success' && steps.frontend.outcome == 'success'
        run: |
          curl -X POST http://13.95.23.193:5000/webhook \
          -H "Content-Type: application/json" \
          -d '{"secret": "${{ secrets.WEBHOOK_SECRET }}"}'
```
* v tem koraku pošljemo signal za webhook na server
* `if: steps.backend.outcome == 'success' && steps.frontend.outcome == 'success'` ta del kode preveri ali so se prejšnji koraki pravilno izvedli, v kolikor se niso se obvestilo ne pošlje na strežnik
* `run:` je ukaz ki se izvede, v kolikor so se prejšnji koraki izvedli, z ukazom `curl -X POST http://13.95.23.193:5000/webhook` pošlje POST zahtevo na strežnik, v sporočilo dodamo še tip vsebine, kar je `application/json` in webhook secret, kar je niz znakov, ki se potem na strežniku tudi preverja

## Webhook [DD-148](https://kompajler.atlassian.net/browse/DD-148)

Na strežniku za webhook signal poslušamo s pomočjo python skripe.
```py
from flask import Flask, request
import os

app = Flask(__name__)

WEBHOOK_SECRET = 'xxxxxxxxxxxxxx'

@app.route('/webhook', methods=['POST'])
def webhook():
        print("WEBHOOK RECIEVED, validating secret")
        data = request.get_json()

        if data and 'secret' in data and data['secret'] == WEBHOOK_SECRET:

                print("SECRET IS VALID, RUNNING DOCKER COMMANDS!")

                os.system("docker stop $(docker ps -q)")
                os.system("docker rm $(docker ps -aq)")
                os.system("docker rmi -f $(docker images -aq)")
                os.system("docker pull aljosaferi/sistemska_administracija:frontend-prod")
                os.system("docker pull aljosaferi/sistemska_administracija:backend-prod")



                os.system("docker run -d --name backend-container -p 3001:3001 aljosaferi/sistemska_administracija:backend-prod")
                os.system("docker run -d --name frontend-container -p 3000:3000 aljosaferi/sistemska_administracija:frontend-prod")
                return 'Webhook received successfully', 200
        else:
                print ("POST request recieved with invalid/no secret")
                return 'Invalid secret', 403

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```
* Najprej uvozimo knjižnice in definiramo `WEBHOOK_SECRET = 'xxxxxxxxxxxxxx'`, ki ga bomo preverjali.
* `@app.route('/webhook', methods=['POST'])` in `def webhook():` definirata končno točko, ki sprejema samo POST zahteve
* `data = request.get_json()` pridobi JSON podatke iz POST zahteve
* v koraku `if data and 'secret' in data and data['secret'] == WEBHOOK_SECRET:` preverimo ali zahteva vsebuje skrivnost, če jo gremo na naslednji korak, če ne vrnemo `return 'Invalid secret', 403`
* `os.system` ukazi najprej ustavijo trenutne docker slike, jih izbrišejo, iz Docker Hub potegnejo nove in jih zaženejo, če se vse pravilno zažene vrnemo 
`return 'Webhook received successfully', 200`
* `app.run(host='0.0.0.0', port=5000)` zažene Flask aplikacijo na vratih 5000

Aplikacijo v terminalnem oknu zaženemo z ukazom `python3 app.py`