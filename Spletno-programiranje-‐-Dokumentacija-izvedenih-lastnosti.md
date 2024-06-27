# Spletna storitev

## Generiranje express okolja [[DD-35]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-35)
Projekt je bil generiran s pomočjo ogrodja [**express**](https://expressjs.com/), ki deluje nad Node.js.

1. Da lahko uporabimo express generator, ga naložimo z ukazom `npm install express-generator -g` v konzoli
2. Projekt generiramo z ukazom `express --view=hbs backend`, kjer za poglede uporabimo **handlebars**, 'backend' pa predstavlja ime projekta

<table style="border: none;">
  <tr style="border: none;">
    <td style="border: none;">
      <img src="https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/45450fea-54a9-4770-b60b-b3a83ca529d3" alt="image description" style="width: 100%; max-width: 200px; border: none;">
    </td>
    <td style="vertical-align: top; border: none;">
      <p>Tako smo dobili direktorij <strong>backend</strong>, ki med drugim vsebuje datoteko <strong>app.js</strong>.</p>
      <p>Ta datoteka predstavlja vstopno točko aplikacije, kjer definiramo <strong>vmesno programsko opremo</strong> (middleware) in <strong>poti</strong> (routes).</p>
    </td>
  </tr>
</table>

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



