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

Za generiranje **modela** (model), **kontrolerja (controller) in **poti** (routes) uporabimo [**express-mongoose-generator**](https://github.com/DamienP33/express-mongoose-generator), ki ga naložimo z ukazom

`npm install express-mongoose-generator -g`

Nato v direktoriju **backend** uporabimo ukaz `mongoose-gen`. 

Najprej Pod 'Model Name' vpišemo **ime zbirke** (collection-a), nato pa pod 'Field Name' dodajamo **imena lastnosti** (properties) in pod 'Field Type' **tip** lastnosti.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/85acfa3f-8818-45ea-995f-a49dfb175787)

Zgenerirali so se 3 novi direktoriji: **models**, **routes** in **controllers**. V njih pa najdemo naslednje datoteke:

* **userModel.js** - model za uporabnika

```js
var mongoose = require('mongoose');
var Schema   = mongoose.Schema;

var userSchema = new Schema({
	'username' : String,
	'firstName' : String,
	'lastName' : String,
	'email' : String,
	'password' : String,
	'profilePhoto' : {
	 	type: Schema.Types.ObjectId,
	 	ref: 'profilePhoto'
	},
	'userType' : String
});

module.exports = mongoose.model('user', userSchema);

```

* **userRoutes.js** - poti za uporabnika

```js
var express = require('express');
var router = express.Router();
var userController = require('../controllers/userController.js');

/*
 * GET
 */
router.get('/', userController.list);

/*
 * GET
 */
router.get('/:id', userController.show);

/*
 * POST
 */
router.post('/', userController.create);

/*
 * PUT
 */
router.put('/:id', userController.update);

/*
 * DELETE
 */
router.delete('/:id', userController.remove);

module.exports = router;
```

* **userController.js** - kontroler za uporabnika

```js
var UserModel = require('../models/userModel.js');

/**
 * userController.js
 *
 * @description :: Server-side logic for managing users.
 */
module.exports = {

    /**
     * userController.list()
     */
    list: function (req, res) {
        UserModel.find(function (err, users) {
            if (err) {
                return res.status(500).json({
                    message: 'Error when getting user.',
                    error: err
                });
            }

            return res.json(users);
        });
    },

    /**
     * userController.show()
     */
    show: function (req, res) {
        var id = req.params.id;

        UserModel.findOne({_id: id}, function (err, user) {
            if (err) {
                return res.status(500).json({
                    message: 'Error when getting user.',
                    error: err
                });
            }

            if (!user) {
                return res.status(404).json({
                    message: 'No such user'
                });
            }

            return res.json(user);
        });
    },

    /**
     * userController.create()
     */
    create: function (req, res) {
        var user = new UserModel({
			username : req.body.username,
			firstName : req.body.firstName,
			lastName : req.body.lastName,
			email : req.body.email,
			password : req.body.password,
			profilePhoto : req.body.profilePhoto,
			userType : req.body.userType
        });

        user.save(function (err, user) {
            if (err) {
                return res.status(500).json({
                    message: 'Error when creating user',
                    error: err
                });
            }

            return res.status(201).json(user);
        });
    },

    /**
     * userController.update()
     */
    update: function (req, res) {
        var id = req.params.id;

        UserModel.findOne({_id: id}, function (err, user) {
            if (err) {
                return res.status(500).json({
                    message: 'Error when getting user',
                    error: err
                });
            }

            if (!user) {
                return res.status(404).json({
                    message: 'No such user'
                });
            }

            user.username = req.body.username ? req.body.username : user.username;
			user.firstName = req.body.firstName ? req.body.firstName : user.firstName;
			user.lastName = req.body.lastName ? req.body.lastName : user.lastName;
			user.email = req.body.email ? req.body.email : user.email;
			user.password = req.body.password ? req.body.password : user.password;
			user.profilePhoto = req.body.profilePhoto ? req.body.profilePhoto : user.profilePhoto;
			user.userType = req.body.userType ? req.body.userType : user.userType;
			
            user.save(function (err, user) {
                if (err) {
                    return res.status(500).json({
                        message: 'Error when updating user.',
                        error: err
                    });
                }

                return res.json(user);
            });
        });
    },

    /**
     * userController.remove()
     */
    remove: function (req, res) {
        var id = req.params.id;

        UserModel.findByIdAndRemove(id, function (err, user) {
            if (err) {
                return res.status(500).json({
                    message: 'Error when deleting the user.',
                    error: err
                });
            }

            return res.status(204).json();
        });
    }
};
```


### Ustvari model za uporabnike [[DD-201]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-201)

Da bodo podatki, ki bodo shranjeni v podatkovno bazo, veljavni dodamo omejitev **required**. S tem zagotovimo, da objekt mora imeti dano lastnost, drugače mongoose javi **napako**. Prav tako omejimo vrednosti, ki jih lahko ima lastnost userType z uporabo **enum**

```js
var userSchema = new Schema({
	'username' : { type: String, required: true },
	'firstName' : { type: String, required: true },
	'lastName' : { type: String, required: true },
	'email' : { type: String, required: true },
	'password' : { type: String, required: true },
	'profilePhoto' : {
	 	type: Schema.Types.ObjectId,
	 	ref: 'profilePhoto',
		required: true
	},
	'userType' : { type: String, enum: ['regular', 'restaurantOwner', 'admin'], required: true }
});
```

V primeru, da bo uporabnik tipa **'restaurantOwner'**, bo lahko lastnik restavracij. Zato v model dodamo virtualno polje (virtual array) **restaurants**

```js
userSchema.virtual('restaurants', {
	ref: 'restaurant',
	localField: '_id',
	foreignField: 'owner'
})
```

Ker želimo, da se uporabnikovo geslo pred shranjevanjem v bazo **zašifrira** (hash-a) z ukazom `npm install bycrypt` dodamo modul **bycrypt**.
```json
"bcrypt": "^5.1.1",
```
Nato v modelu uporabimo kljuko (hook-a) **pre**, ki nam omogoča, da se pred danim dogodkom izvede del kode, ki ga definiramo. V tem primeru je to dogodek **'save'**.

```js
userSchema.pre('save', function(next) {
	var user = this;
	if (!user.isModified('password')) {
        return next();
    }
	bcrypt.hash(user.password, 10, function(err, hash){
		if(err){
			return next(err);
		}
		user.password = hash;
		next();
	});
});
```

Prav tako želimo, da se ob **brisanju uporabnika** izbriše tudi njegova **profilna slika** in njegove **restavracije** (če jih ima), uporabimo kljuko **pre** tudi ob dogodku 'findOneAndDelete' (najdi enega in ga izbriši).

```js
userSchema.pre('findOneAndDelete', async function(next) {
	try {
		const user = await this.model.findOne(this.getFilter()).populate('restaurants');

		if(user) {
			if (user.profilePhoto.toString() !== process.env.DEFAULT_AVATAR_ID) {
				await PhotoModel.findOneAndDelete({ _id: user.profilePhoto });
			}
			await RestaurantModel.updateMany(
				{}, 
				{ $pull: { ratings: { user: user._id } } }
			);
			if(user.userType === "restaurantOwner") {
				for (let restaurantId of user.restaurants) {
					await RestaurantModel.findOneAndDelete({_id: restaurantId})
				}
			}
		}
		next()
	} catch(error) {
		next(error)
	}
});
```

### Dodaj poti (routes) za uporabnike [[DD-274]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-274)

Ker je datoteka **userRoutes.js** zgenerirana ustrezno, je ni treba spreminjati. Da pa se bo ob zahtevah z naslovi, ki se začnejo s `/users/`, uporabil ustrezni usmernik (router) moramo v datoteko **app.js** dodati naslednje:

```js
var usersRouter = require('./routes/userRoutes.js');
//...
app.use('/users', usersRouter);
```

### Ustvari kontroler za uporabnike [[DD-282]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-282)

Ker je **express-mongoose-generator** zastareli modul, posodobimo funkcije, tako, da namesto **povratnih klicev** (Callback) uporabljajo **Obljube** (Promise). Prav tako dodamo nekatere varnostne funkcionalnosti.

* **list** - vrne seznam uporabnikov

```js
list: function (req, res) {
    UserModel.find()
    .select('-password')          // 👈 Ne vključuje gesel uporabnikov
    .populate('profilePhoto')     // 👈 Pridobi profilno sliko uporabnika
    .then(users => {
        return res.json(users);   // 👈 V primeru, da je vse v redu vrne seznam uporabnikov
    })
    .catch(err => {               // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting users.',
            error: err
        });
    })
},
```

* **show** - vrne enega uporabnika

```js
show: function (req, res) {
    var id = req.params.id;           // 👈 Iz zahteve pridobi id uporabnika, katerega podatke želimo
    
    UserModel.findOne({_id: id})
    .select('-password')              // 👈 Ne vključuje gesla uporabnika
    .populate('profilePhoto')         // 👈 Pridobi profilno sliko uporabnika
    .populate({                       // 👈 Pridobi restavracije uporabnika (če jih ima)
        path: 'restaurants',
        populate: { path: 'menus' }
    })
    .then(user => {                   // 👈 V primeru, da je vse v redu vrne uporabnika
        if (!user) {
            return res.status(404).json({
                message: 'No such user'
            });
        }

        return res.json(user);
    })
    .catch(err => {                   // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting user.',
            error: err
        });
    });
},
```

* **create** - ustvari uporabnika

```js
create: async function (req, res) {
    if(req.body.userType === "admin") {        // 👈 Če želimo ustvariti uporabnika tipa admin
        try {
            const user = await UserModel.findById(req.user._id);
            if(!user) {
                return res.status(404).json({
                    message: 'User does not exist',
                    });
                }

            if(user.userType !== "admin") {    // 👈 in nismo prijavljeni kot admin, vrne napako
                return res.status(403).json({
                    message: "Non-admin users are not allowed to create admin accounts",
                });
            }
        } catch(err) {
            return res.status(500).json({
                message: 'Cannot create admin account',
                error: err
            });
        }
    }

    try {
        var user = new UserModel({             // 👈 Ustvarimo novega uporabnika
            username : req.body.username,
            firstName : req.body.firstName,
            lastName : req.body.lastName,
            email : req.body.email,
            password : req.body.password,
            profilePhoto : process.env.DEFAULT_AVATAR_ID,
            userType : req.body.userType,
        });

    } catch(err) {                             // 👈 Če ob ustvarjanju objekta pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Cannot create account',
            error: err
        });
    }

    user.save()                                // 👈 Uporabnika shranimo v bazo
    .then(user => {                            // 👈 Če je vse v redu, vrnemo ustvarjenega uporabnika
        return res.status(201).json(user);
    })
    .catch(err => {                            // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when creating user',
            error: err
        });
    });
},
```

* **update** - posodobi uporabnika

```js
update: function (req, res) {
    var id = req.params.id;            // 👈 Iz zahteve pridobi id uporabnika, ki ga želimo spremeniti

    UserModel.findOne({_id: id})
    .populate('profilePhoto')          // 👈 Pridobi profilno sliko uporabnika
    .then(user => {                    
        if (!user) {                   // 👈 Če tak uporabnik ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such user'
            });
        }

        user.username = req.body.username ? req.body.username : user.username;
        user.firstName = req.body.firstName ? req.body.firstName : user.firstName;
        user.lastName = req.body.lastName ? req.body.lastName : user.lastName;
        user.email = req.body.email ? req.body.email : user.email;
        if (req.body.password) {
            user.password = req.body.password;
        }

        user.save()                    // 👈 Uporabnika shranimo v bazo
        .then(user => {                // 👈 Če je vse v redu, vrnemo spremenjenega uporabnika
            return res.status(201).json(user);
        })
        .catch(err => {                // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({
            message: 'Error when creating user',
            error: err
            });
        });
    })
    .catch(err => {                    // 👈 Če ob iskanju uporabnika pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting user',
            error: err
        });
    });
},
```

* **remove** - odstrani uporabnika

```js
remove: function (req, res) {
    var id = req.params.id;                  // 👈 Iz zahteve pridobi id uporabnika, ki ga želimo izbrisati
    UserModel.findOneAndDelete({ _id: id })  // 👈 Poišče uporabnika iz baze in ga izbriše
    .then(user => {                          // 👈 Če tak uporabnik ne obstaja vrnemo kodo 404
        if (!user) {
            return res.status(404).json({
                message: 'No such user'
            });
        }

        return res.status(204).json();
    })
    .catch(err => {                          // 👈 Če ob brisanju uporabnika pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when deleting the user.',
            error: err
        });
    });
},
```

---

## Kot uporabnik želim pridobiti podatke o restavracijah [[DD-40]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-40)

Podobno kot za uporabnike generiramo **model**, **poti** in **kontroler** z ukazom `mongoose-gen`.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/a334e502-4288-4810-b7f6-d2780b7fe263)

### Ustvari model za restavracije [[DD-283]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-283)

Zgeneriran model posodobimo tako, da dodamo **omejitve required**. Ker mongoose-gen ne omogoča, da definiramo **tip elementov** polja, jih vnesemo ročno.

```js
var restaurantSchema = new Schema({
	'name' : { type: String, required: true },
	'address' : { type: String, required: true },
	'owner' : {
		type: Schema.Types.ObjectId,
		ref: 'user',
		required: true
	},
	'photo' : {
		type: Schema.Types.ObjectId,
		ref: 'photo',
		required: true
	},
	'mealPrice' : { type: Number, required: true },
	'mealSurcharge' : { type: Number, required: true },
	'workingHours' : {                                        // 👈 workingHours spremenimo v array objektov
		type: [{
			day: { type: String, required: true },    // 👈 dan v tednu
			open: { type: String, required: true },   // 👈 ob kateri uri se na ta dan restavracija odpre
			close: { type: String, required: true }   // 👈  ob kateri uri se na ta dan restavracija zapre
		}],
		required: true
	},
	'tags' : {
		type: [{
			type: mongoose.Schema.Types.ObjectId,
			ref: 'tag',
			required: true 
		}],
		required: true,
		default : []                                      // 👈 privzeto prazno polje
	},
    },
},
```

### Dodaj poti (routes) za restavracije [[DD-284]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-284)

Ker je datoteka restaurantRoutes.js zgenerirana ustrezno, je ni treba spreminjati. Da pa se bo ob zahtevah z naslovi, ki se začnejo s /restaurants/, uporabil ustrezni usmernik (router) moramo v datoteko app.js dodati naslednje:

```js
var restaurantsRouter = require('./routes/restaurantRoutes.js');
/...
app.use('/restaurants', restaurantsRouter);
```

### Ustvari kontroler za restavracije [[DD-283]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-283)

Ker je **express-mongoose-generator** zastareli modul, posodobimo funkcije, tako, da namesto **povratnih klicev** (Callback) uporabljajo **Obljube** (Promise). Prav tako dodamo nekatere varnostne funkcionalnosti.

* **list** - vrne seznam restavracij

```js
list: function (req, res) {
    RestaurantModel.find(filter)
    .populate('tags')
    .populate('photo')                  // 👈 Pridobi sliko restavracije
    .then(restaurants => {
        return res.json(restaurants);   // 👈 V primeru, da je vse v redu vrne seznam restavracij
    }).catch(err => {                   // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({   
            message: 'Error when getting restaurants.',
            error: err
        });
    });
},
```

* **show** - vrne eno restavracijo

```js
show: function (req, res) {
    var id = req.params.id;                 // 👈 Iz zahteve pridobi id restavracije, katere podatke želimo

    RestaurantModel.findOne({_id: id})
    .populate('menus')                      // 👈 Pridobi menije restavracije
    .populate('photo')                      // 👈 Pridobi sliko restavracije
    .then(restaurant => {                   
        if (!restaurant) {                  // 👈 V primeru, da taka restavracija ne obstaja vrne kodo 404
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        return res.json(restaurant);        // 👈 V primeru, da je vse v redu vrne restavracijo
    })
    .catch(err => {
        return res.status(500).json({       // 👈 Če pride do napake, vrne kodo 500
            message: 'Error when getting restaurant.',
            error: err
        });
    });
},
```

* **create** - ustvari restavracijo

```js
create: async function (req, res) {
    var ownerId = req.user._id;                            // 👈 Če restavracijo ustvarja lastnik restavracije
    if(req.body.owner && req.user.userType === 'admin') {  // 👈 Če restavracijo ustvarja administrator
        ownerId = req.body.owner;                          // 👈 Eksplicitno nastavimo lastnika
    }

    var restaurant = new RestaurantModel({
        name : req.body.name,
        address : req.body.address,
        owner : ownerId,
        photo : process.env.DEFAULT_RESTAURANT_PHOTO_ID,
        mealPrice : req.body.mealPrice,
        mealSurcharge : req.body.mealSurcharge,
        workingHours : req.body.workingHours,
        location : coords,
    });

    restaurant.save()                                      // 👈 Restavracijo shranimo v bazo
    .then(restaurant => {                                  // 👈 Če je vse v redu, vrnemo ustvarjeno restavracijo
        return res.status(201).json(restaurant)
    })
    .catch(err => {                                        // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
        console.log("ERROR" + err);
        return res.status(500).json({
            message: 'Error when creating restaurant',
            error: err
        });
    });
},
```

* **update** - posodobi restavracijo

```js
update: function (req, res) {
    var id = req.params.id;                                     // 👈 Iz zahteve pridobi id restavracije, ki jo želimo spremeniti

    var ownerId = req.user._id;                                 // 👈 Če restavracijo spreminja lastnik restavracije
    if(req.body.owner && req.user.userType === 'admin') {       // 👈 Če restavracijo spreminja administrator
        ownerId = req.body.owner;                               // 👈 Eksplicitno nastavimo lastnika
    }

    RestaurantModel.findOne({_id: id})
    .then(restaurant => {
        if (!restaurant) {                                      // 👈 Če taka restavracija ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        restaurant.name = req.body.name ? req.body.name : restaurant.name;
        restaurant.address = req.body.address ? req.body.address : restaurant.address;
        restaurant.owner = ownerId;
        restaurant.photo = req.body.photo ? req.body.photo : restaurant.photo;
        restaurant.mealPrice = req.body.mealPrice ? req.body.mealPrice : restaurant.mealPrice;
        restaurant.mealSurcharge = req.body.mealSurcharge ? req.body.mealSurcharge : restaurant.mealSurcharge;
        restaurant.workingHours = req.body.workingHours ? req.body.workingHours : restaurant.workingHours;

        restaurant.save()                                       // 👈 Restavracijo shranimo v bazo
        .then(restaurant => {                                   // 👈 Če je vse v redu, vrnemo spremenjeno restavracijo
            return res.json(restaurant);
        })
        .catch(err => {                                         // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when updating restaurant.',
                error: err
            });
        });
    })
    .catch(err => {                                             // 👈 Če ob iskanju restavracije pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting restaurant',
            error: err
        });
    });
},
```

* **remove** - odstrani restavracijo

```js
remove: function (req, res) {
    var id = req.params.id;                         // 👈 Iz zahteve pridobi id restavracije, ki ga želimo izbrisati

    RestaurantModel.findOneAndDelete({ _id: id })   // 👈 Poišče restavracijo iz baze in jo izbriše
    .then(restaurant => {                           // 👈 Če taka restavracija ne obstaja vrnemo kodo 404
        if (!restaurant) {
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        return res.status(204).json();
    })
    .catch(err => {                                 // 👈 Če ob brisanju restavracije pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when deleting the restaurant.',
            error: err
        });
    });
}
```

---

## Kot uporabnik želim pridobiti podatke o restavracijah [[DD-40]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-40)

Podobno kot za uporabnike generiramo **model**, **poti** in **kontroler** z ukazom `mongoose-gen`.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/a334e502-4288-4810-b7f6-d2780b7fe263)

### Ustvari model za restavracije [[DD-283]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-283)

Zgeneriran model posodobimo tako, da dodamo **omejitve required**. Ker mongoose-gen ne omogoča, da definiramo **tip elementov** polja, jih vnesemo ročno.

```js
var restaurantSchema = new Schema({
	'name' : { type: String, required: true },
	'address' : { type: String, required: true },
	'owner' : {
		type: Schema.Types.ObjectId,
		ref: 'user',
		required: true
	},
	'photo' : {
		type: Schema.Types.ObjectId,
		ref: 'photo',
		required: true
	},
	'mealPrice' : { type: Number, required: true },
	'mealSurcharge' : { type: Number, required: true },
	'workingHours' : {                                        // 👈 workingHours spremenimo v array objektov
		type: [{
			day: { type: String, required: true },    // 👈 dan v tednu
			open: { type: String, required: true },   // 👈 ob kateri uri se na ta dan restavracija odpre
			close: { type: String, required: true }   // 👈  ob kateri uri se na ta dan restavracija zapre
		}],
		required: true
	},
	'tags' : {
		type: [{
			type: mongoose.Schema.Types.ObjectId,
			ref: 'tag',
			required: true 
		}],
		required: true,
		default : []                                      // 👈 privzeto prazno polje
	},
    },
},
```

### Dodaj poti (routes) za restavracije [[DD-284]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-284)

Ker je datoteka restaurantRoutes.js zgenerirana ustrezno, je ni treba spreminjati. Da pa se bo ob zahtevah z naslovi, ki se začnejo s /restaurants/, uporabil ustrezni usmernik (router) moramo v datoteko app.js dodati naslednje:

```js
var restaurantsRouter = require('./routes/restaurantRoutes.js');
/...
app.use('/restaurants', restaurantsRouter);
```

### Ustvari kontroler za restavracije [[DD-283]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-283)

Ker je **express-mongoose-generator** zastareli modul, posodobimo funkcije, tako, da namesto **povratnih klicev** (Callback) uporabljajo **Obljube** (Promise). Prav tako dodamo nekatere varnostne funkcionalnosti.

* **list** - vrne seznam restavracij

```js
list: function (req, res) {
    RestaurantModel.find(filter)
    .populate('tags')
    .populate('photo')                  // 👈 Pridobi sliko restavracije
    .then(restaurants => {
        return res.json(restaurants);   // 👈 V primeru, da je vse v redu vrne seznam restavracij
    }).catch(err => {                   // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({   
            message: 'Error when getting restaurants.',
            error: err
        });
    });
},
```

* **show** - vrne eno restavracijo

```js
show: function (req, res) {
    var id = req.params.id;                 // 👈 Iz zahteve pridobi id restavracije, katere podatke želimo

    RestaurantModel.findOne({_id: id})
    .populate('menus')                      // 👈 Pridobi menije restavracije
    .populate('photo')                      // 👈 Pridobi sliko restavracije
    .then(restaurant => {                   
        if (!restaurant) {                  // 👈 V primeru, da taka restavracija ne obstaja vrne kodo 404
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        return res.json(restaurant);        // 👈 V primeru, da je vse v redu vrne restavracijo
    })
    .catch(err => {
        return res.status(500).json({       // 👈 Če pride do napake, vrne kodo 500
            message: 'Error when getting restaurant.',
            error: err
        });
    });
},
```

* **create** - ustvari restavracijo

```js
create: async function (req, res) {
    var ownerId = req.user._id;                            // 👈 Če restavracijo ustvarja lastnik restavracije
    if(req.body.owner && req.user.userType === 'admin') {  // 👈 Če restavracijo ustvarja administrator
        ownerId = req.body.owner;                          // 👈 Eksplicitno nastavimo lastnika
    }

    var restaurant = new RestaurantModel({
        name : req.body.name,
        address : req.body.address,
        owner : ownerId,
        photo : process.env.DEFAULT_RESTAURANT_PHOTO_ID,
        mealPrice : req.body.mealPrice,
        mealSurcharge : req.body.mealSurcharge,
        workingHours : req.body.workingHours,
        location : coords,
    });

    restaurant.save()                                      // 👈 Restavracijo shranimo v bazo
    .then(restaurant => {                                  // 👈 Če je vse v redu, vrnemo ustvarjeno restavracijo
        return res.status(201).json(restaurant)
    })
    .catch(err => {                                        // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
        console.log("ERROR" + err);
        return res.status(500).json({
            message: 'Error when creating restaurant',
            error: err
        });
    });
},
```

* **update** - posodobi restavracijo

```js
update: function (req, res) {
    var id = req.params.id;                                     // 👈 Iz zahteve pridobi id restavracije, ki jo želimo spremeniti

    var ownerId = req.user._id;                                 // 👈 Če restavracijo spreminja lastnik restavracije
    if(req.body.owner && req.user.userType === 'admin') {       // 👈 Če restavracijo spreminja administrator
        ownerId = req.body.owner;                               // 👈 Eksplicitno nastavimo lastnika
    }

    RestaurantModel.findOne({_id: id})
    .then(restaurant => {
        if (!restaurant) {                                      // 👈 Če taka restavracija ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        restaurant.name = req.body.name ? req.body.name : restaurant.name;
        restaurant.address = req.body.address ? req.body.address : restaurant.address;
        restaurant.owner = ownerId;
        restaurant.photo = req.body.photo ? req.body.photo : restaurant.photo;
        restaurant.mealPrice = req.body.mealPrice ? req.body.mealPrice : restaurant.mealPrice;
        restaurant.mealSurcharge = req.body.mealSurcharge ? req.body.mealSurcharge : restaurant.mealSurcharge;
        restaurant.workingHours = req.body.workingHours ? req.body.workingHours : restaurant.workingHours;

        restaurant.save()                                       // 👈 Restavracijo shranimo v bazo
        .then(restaurant => {                                   // 👈 Če je vse v redu, vrnemo spremenjeno restavracijo
            return res.json(restaurant);
        })
        .catch(err => {                                         // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when updating restaurant.',
                error: err
            });
        });
    })
    .catch(err => {                                             // 👈 Če ob iskanju restavracije pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting restaurant',
            error: err
        });
    });
},
```

* **remove** - odstrani restavracijo

```js
remove: function (req, res) {
    var id = req.params.id;                         // 👈 Iz zahteve pridobi id restavracije, ki ga želimo izbrisati

    RestaurantModel.findOneAndDelete({ _id: id })   // 👈 Poišče restavracijo iz baze in jo izbriše
    .then(restaurant => {                           // 👈 Če taka restavracija ne obstaja vrnemo kodo 404
        if (!restaurant) {
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        return res.status(204).json();
    })
    .catch(err => {                                 // 👈 Če ob brisanju restavracije pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when deleting the restaurant.',
            error: err
        });
    });
}
```


---




















V datoteki **userController** posodobimo funkcijo **create** tako, da preden uporabnika ustvarimo, preverimo ali uporabnik s takim uporabniškim imenom v bazi že obstaja.

```js
const existingUser = await UserModel.findOne({ username: req.body.username });
                                     // ☝️ Poiščemo uporabnika z tem uporabniškim imenom
if (existingUser) {                  // 👈 Če tak uporabnik obstaja, vrnemo napako
    return res.status(400).json({
        message: 'Uporabnik s takim uporabniškim imenom že obstaja',
    });
}
//...                                // 👈 V nasprotnem primeru ustvarimo uporabnika
```


---

Shemi za uporabnika pa dodamo statično metodo **authenticate**, s katero preverimo, ali se vneseno geslo in geslo v bazi (ki je zašifrirano) ujemata.

```js
userSchema.statics.authenticate = function(username, password, callback){
	User.findOne({username: username})
	.populate('profilePhoto')
	.then(user => {
		if(!user) {
			var err = new Error("User not found.");
			err.status = 401;
			return callback(err);
		} 
		bcrypt.compare(password, user.password, function(err, result){
			if(result === true){
				return callback(null, user);
			} else{
				return callback();
			}
		});
	})
	.catch(err => {
		return callback(err);
	});
}
```







