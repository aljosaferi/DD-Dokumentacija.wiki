# Spletna storitev

## Generiranje express okolja [[DD-35]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-35)
Projekt je bil generiran s pomočjo ogrodja [**express**](https://expressjs.com/), ki deluje nad Node.js.

1. Da lahko uporabimo express generator, ga naložimo z ukazom `npm install express-generator -g` v konzoli
2. Projekt generiramo z ukazom `express --view=hbs backend`, kjer za poglede uporabimo **handlebars**, 'backend' pa predstavlja ime projekta

Tako smo dobili direktorij **backend**, ki med drugim vsebuje datoteko **app.js**.

![Direktorij backend](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/45450fea-54a9-4770-b60b-b3a83ca529d3)

Ta datoteka predstavlja vstopno točko aplikacije, kjer definiramo **vmesno programsko opremo** (middleware) in **poti** (routes).

Direktorij prav tako vsebuje datoteko **package.json**, ki predstavlja konfiguracijsko datoteko generiranega projekta.
```json
{
  "name": "backend",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "node ./bin/www"
  },
  "dependencies": {
    "cookie-parser": "~1.4.4",
    "debug": "~2.6.9",
    "express": "~4.16.1",
    "hbs": "~4.0.4",
    "http-errors": "~1.6.3",
    "morgan": "~1.9.1"
  }
}
```

**dependencies** predstavlja seznam odvisnosti našega projekta.

Zagon projekta:
1. Z ukazom `cd backend` se pomaknemo v direktorij backend. 
2. Naložimo odvisnosti z ukazom `npm install`
3. Projekt poženemo z ukazom `npm start`

Privzeto aplikacija teče na vratih **3000**, kar pa lahko spremenimo znotraj direktorija **bin** v datoteki **www**.
```js
var port = normalizePort(process.env.PORT || '3000');
app.set('port', port);
```

---

## Dodajanje mongoose v backend [[DD-102]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-102)

Za lažje delo s podatkovno bazo uporabimo [mongoose](https://mongoosejs.com/), ki je orodje, ki slika podatke iz baze v objekte v kodi in obratno.

Namestimo ga tako, da v direktoriju **backend** uporabimo ukaz `npm install mongoose`. Tako se nam **mongoose** prikaže kot ena izmed **odvisnosti** projekta v datoteki **package.json**.

```json
"dependencies": {
    "cookie-parser": "~1.4.4",
    "debug": "~2.6.9",
    "express": "^4.19.2",
    "hbs": "^4.2.0",
    "http-errors": "~1.6.3",
    "mongoose": "^8.3.3", 👈
    "morgan": "~1.9.1",
    "nodemon": "^3.1.0"
  }
```

---

## Povezava z MongoDB [[DD-36]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-36)

Da se povežemo s podatkovno bazo uporabimo **mongoose**. V datoteko **app.js** dodamo povezavo:

```js
var mongoose = require("mongoose");
var mongoDB = "mongodb+srv://username:password@studentskaprehrana.acigcoy.mongodb.net/data?retryWrites=true&w=majority&appName=studentskaPrehrana"
mongoose.connect(mongoDB);
mongoose.Promise = global.Promise;
var db = mongoose.connection;
db.on('error', console.error.bind(console, 'MongoDB connection error:'));
```

Ker **MongoDB** privzeto dovoli le povezave iz IP-naslovov, ki so na **dovoljenem seznamu** (whitelist-u) moramo naslov strežnika, na katerem storitev teče vanj tudi dodat.

To storimo tako, da se v navigacijski vrstici na levi pod **Varnost** (Security) pomaknemo pod **Dostop do omrežja** (Network Access) in dodamo IP-naslov.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/9f6b7657-58a5-4601-8f07-b0dd3ee55e21)

---

## Omejitev dostopa do strani s CORS [[DD-106]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-106)

Ker želimo, da lahko do storitve dostopamo le iz določenih domen, uporabimo [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) (Cross-origin-resource-sharing).

Namestimo ga tako, da v direktoriju **backend** uporabimo ukaz `npm install cors`. Tako se nam **cors** prikaže kot ena izmed **odvisnosti** projekta v datoteki **package.json**.

```json
"dependencies": {
    "cookie-parser": "~1.4.4",
    "cors": "^2.8.5", 👈 
    "debug": "~2.6.9",
    "express": "^4.19.2",
    "hbs": "^4.2.0",
    "http-errors": "~1.6.3",
    "mongoose": "^8.3.3",
    "morgan": "~1.9.1",
    "nodemon": "^3.1.0"
  }
```

Nato V datoteko **app.js** dodamo naslednje:

```js
var cors = require('cors');
var allowedOrigins = ['http://ipAddress:3000', 'http://ipAddress:3001']; // 👈 Dovoljene domene
app.use(cors({                        // 👈 Doda CORS kot vmesno programsko opremo (middleware)
  credentials: true,
  origin: function(origin, callback){
    // Allow requests with no origin (mobile apps, curl)
    if(!origin) return callback(null, true);
    if(allowedOrigins.indexOf(origin)===-1){
      var msg = "The CORS policy does not allow access from the specified Origin.";
      return callback(new Error(msg), false);
    }
    return callback(null, true);
  }
}));
```

---

## Odstrani poglede ('views') [[DD-107]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-107)

Ogrodje Express privzeto generira projekt tako, da ta uporablja **poglede** (views). Ker razvijamo REST storitev pogledov **ne** potrebujemo in jih odstranimo tako, da izbrišemo direktorij **views**.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/06097a03-08d2-4585-a355-3288ca26657a)

Iz datoteke **app.js** odstranimo del kode:

```js
// view engine setup
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'hbs');
```

Ter odstranimo **'hbs'** iz **odvisnosti** projekta, oziroma uporabimo ukaz `npm uninstall hbs`.
```json
"hbs": "^4.2.0",
```

---

## Kot uporabnik želim pridobiti podatke o uporabnikih [[DD-42]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-42)










