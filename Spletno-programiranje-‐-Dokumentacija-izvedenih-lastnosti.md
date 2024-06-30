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

Ker je datoteka **restaurantRoutes.js** zgenerirana ustrezno, je ni treba spreminjati. Da pa se bo ob zahtevah z naslovi, ki se začnejo s /restaurants/, uporabil ustrezni usmernik (router) moramo v datoteko app.js dodati naslednje:

```js
var restaurantsRouter = require('./routes/restaurantRoutes.js');
//...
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
    var id = req.params.id;                         // 👈 Iz zahteve pridobi id restavracije, ki jo želimo izbrisati

    RestaurantModel.findOneAndDelete({ _id: id })   // 👈 Poišče restavracijo iz baze in jo izbriše
    .then(restaurant => {                           
        if (!restaurant) {                          // 👈 Če taka restavracija ne obstaja vrnemo kodo 404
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

## Kot uporabnik želim pridobiti slike restavracij in uporabnikov [[DD-109]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-109)

Podobno kot za uporabnike generiramo **model**, **poti** in **kontroler** z ukazom `mongoose-gen`.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/e71307ad-c589-482c-9518-f829576e4cff)

### Ustvari model za menije [[DD-285]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-285)

Zgeneriran model posodobimo tako, da dodamo **omejitve required**. Ker mongoose-gen ne omogoča, da definiramo **tip elementov** polja, jih vnesemo ročno.

```js
var menuSchema = new Schema({
	'dish' : { type: String, required: true },
	'sideDishes' : {                             // 👈 sideDishes spremenimo v polje nizov
		type: [{ 
			type: String,
			required: true
		}],
		required: true
	},
	'restaurant' : {
		type: Schema.Types.ObjectId,
		ref: 'restaurant',
		required: true
	},
	'tag' : {
		type: Schema.Types.ObjectId,
		ref: 'tag',
	   	required: true
   },
},
```

### Dodaj poti (routes) za menije [[DD-277]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-277)

Ker je datoteka **menuRoutes.js** zgenerirana ustrezno, je ni treba spreminjati. Da pa se bo ob zahtevah z naslovi, ki se začnejo s /menus/, uporabil ustrezni usmernik (router) moramo v datoteko app.js dodati naslednje:

```js
var menusRouter = require('./routes/menuRoutes.js');
//...
app.use('/menus', menusRouter);
```

### Ustvari kontroler za menije [[DD-286]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-286)

Ker je **express-mongoose-generator** zastareli modul, posodobimo funkcije, tako, da namesto **povratnih klicev** (Callback) uporabljajo **Obljube** (Promise). Prav tako dodamo nekatere varnostne funkcionalnosti.

* **list** - vrne seznam menijev

```js
list: function (req, res) {
    MenuModel.find()
    .populate('tag')                   
    .then(menus => {                      // 👈 V primeru, da je vse v redu vrne seznam menijev
        return res.json(menus);
    })
    .catch(err => {                       // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting menu.',
            error: err
        });
    });
},
```

* **show** - vrne en meni

```js
show: function (req, res) {
    var id = req.params.id;                      // 👈 Iz zahteve pridobi id menija, katerega podatke želimo

    MenuModel.findOne({_id: id})
    .populate('tag')
    .then(menu => {
        if (!menu) {                             // 👈 V primeru, da tak meni ne obstaja vrne kodo 404
            return res.status(404).json({
                message: 'No such menu'
            });
        }

        return res.json(menu);                   // 👈 V primeru, da je vse v redu vrne meni
    })
    .catch(err => {                              // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting menu.',
            error: err
        });
    });
},
```

* **create** - ustvari meni

```js
create: function (req, res) {
    var menu = new MenuModel({
        dish : req.body.dish,
        sideDishes : req.body.sideDishes,
        restaurant : req.body.restaurantId,
        tag : req.body.tag
    });

    menu.save()                             // 👈 Meni shranimo v bazo
    .then(menu => {                         // 👈 Če je vse v redu, vrnemo ustvarjeno restavracijo
        return res.status(201).json(menu);  
    })
    .catch(err => {                         // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when creating menu',
            error: err
        });
    });
},
```

* **update** - posodobi meni

```js
update: function (req, res) {
    var id = req.params.id;                      // 👈 Iz zahteve pridobi id menija, ki ga želimo spremeniti

    MenuModel.findOne({_id: id})
    .then(menu => {           
        if (!menu) {                             // 👈 Če tak meni ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such menu'
            });
        }

        menu.dish = req.body.dish ? req.body.dish : menu.dish;
        menu.sideDishes = req.body.sideDishes ? req.body.sideDishes : menu.sideDishes;
        menu.tag = req.body.tag ? req.body.tag : menu.tag;
        
        menu.save()                              // 👈 Meni shranimo v bazo
        .then(menu => {                          // 👈 Če je vse v redu, vrnemo spremenjen meni
            return res.status(201).json(menu);
        })
        .catch(err => {                          // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({        
                message: 'Error when updating menu.',
                error: err
            });
        })
    })
    .catch(err => {                              // 👈 Če ob iskanju menija pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting menu',
            error: err
        });
    });
},
```

* **remove** - odstrani meni

```js
remove: function (req, res) {
    var id = req.params.id;                      // 👈 Iz zahteve pridobi id menija, ki ga želimo izbrisati

    MenuModel.findOneAndDelete({ _id: id })      // 👈 Poišče meni iz baze in ga izbriše
    .then(menu => {                     
        if (!menu) {                             // 👈 Če tak meni ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such menu'
            });
        }

        return res.status(204).json();
    })
    .catch(err => {                              // 👈 Če ob brisanju menija pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when deleting the menu.',
            error: err
        });
    });
}
```

---

## Kot uporabnik želim pridobiti podatke o menijih [[DD-43]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-43)

Podobno kot za uporabnike generiramo **model**, **poti** in **kontroler** z ukazom `mongoose-gen`.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/3dac3af6-118f-496b-af7d-2642a6c4d8e4)

### Ustvari model za slike [[DD-280]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-280)

Ker moramo slike shraniti, dodamo v generirano datoteko modula [**fs**](https://nodejs.org/api/fs.html) in [**path**](https://nodejs.org/api/path.html), ki sta v **Node.js** privzeta in ju ne dodajamo eksplicitno.

```js
const fs = require('fs');
const path = require('path');
```

Da bodo podatki, ki bodo shranjeni v podatkovno bazo, veljavni dodamo omejitev required.

```js
var photoSchema = new Schema({
	'imagePath' : { type: String, required: true }
});
```

Želimo, da se ob brisanju poti slike iz baze izbriše tudi dejanska datoteka (slika), uporabimo kljuko **pre** ob dogodku 'findOneAndDelete' (najdi enega in ga izbriši).

```js
photoSchema.pre('findOneAndDelete', async function(next) {
	try {
		const photo = await this.model.findOne(this.getFilter());
		if (photo) {
			fs.unlink(path.join(__dirname, '..', 'public', photo.imagePath), err => {
				if (err) {
					console.error('Error when deleting the photo file:', err);
				}
			});
			console.log(5)
		}
		next()
	} catch(error) {
		next(error)
	}
})
```

### Dodaj poti (routes) za menije [[DD-276]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-276)

Naložimo modul [**multer**](https://www.npmjs.com/package/multer), ki omogoča nalaganje datotek (v našem primeru slik).

`npm install multer`

```json
"multer": "^1.4.5-lts.1",
```

V datoteko **photoRoutes.js** vključimo modul **multer** in definiramo pot, kamor se bodo slike shranile

```js
var multer = require('multer');
var upload = multer({dest: 'public/images/'});
```

Prav tako datoteki dodamo nekaj novih poti. 

```js
//POST
router.post('/profilePhoto', upload.single('image'), photoController.createProfilePhoto);                     // 👈 objavi profilno sliko uporabnika
router.post('/restaurantPhoto/:restaurantId', upload.single('image'), photoController.createRestaurantPhoto); // 👈 objavi sliko restavracije

//DELETE
router.delete('/profilePhoto/:id', photoController.removeProfilePhoto);                                       // 👈 zbriši profilno sliko uporabnika
router.delete('/restaurantPhoto/:restaurantId/:id', photoController.removeRestaurantPhoto);                   // 👈 zbriši sliko restavracije
```

Da pa se bo ob zahtevah z naslovi, ki se začnejo s /photos/, uporabil ustrezni usmernik (router) moramo v datoteko app.js dodati naslednje:

```js
var photosRouter = require('./routes/photoRoutes.js');
//...
app.use('/photos', photosRouter);
```

### Ustvari kontroler za slike [[DD-280]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-280)

Ker je **express-mongoose-generator** zastareli modul, posodobimo funkcije, tako, da namesto **povratnih klicev** (Callback) uporabljajo **Obljube** (Promise). Prav tako dodamo nekatere varnostne funkcionalnosti.

* **list** - vrne seznam slik

```js
list: function (req, res) {
    PhotoModel.find()
    .then(photos => {              // 👈 V primeru, da je vse v redu vrne seznam slik
        return res.json(photos);
    })
    .catch(err => {                // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting photo.',
            error: err
        });
    });
},
```

* **show** - vrne eno sliko

```js
show: function (req, res) {
    var id = req.params.id;               // 👈 Iz zahteve pridobi id slike, ki jo želimo

    PhotoModel.findOne({_id: id})
    .then(photo => {
        if (!photo) {                     // 👈 V primeru, da taka slika ne obstaja vrne kodo 404
            return res.status(404).json({
                message: 'No such photo'
            });
        }

        return res.json(photo);           // 👈 V primeru, da je vse v redu vrne sliko
    })
    .catch(err => {                       // 👈 Če pride do napake, vrne kodo 500
        return res.status(500).json({
            message: 'Error when getting photo.',
            error: err
        });
    });
},
```

* **createProfilePhoto** - shrani profilno sliko uporabnika

```js
createProfilePhoto: async function (req, res) {
    try {
        var newPhoto = new PhotoModel({
            imagePath : "/images/" + req.file.filename
        });

        newPhoto = await newPhoto.save();                                    // 👈 Pot do slike shranimo v bazo

        const user = await UserModel.findOne({_id: req.user._id});           // 👈 Poiščemo uporabnika ki mu nastavljamo sliko

        if(user.profilePhoto.toString() !== process.env.DEFAULT_AVATAR_ID) { // 👈 Če uporabnik nima privzete profilne slike
            const oldPhoto = await PhotoModel.findOneAndDelete({_id: user.profilePhoto._id});  // 👈 Staro izbrišemo
        }
        user.profilePhoto = newPhoto._id;
        await user.save();                                                   // 👈 Posodobljenega uporabnika shranimo v bazo
        res.status(200).json(newPhoto);                                      // 👈 Če je vse v redu, vrnemo novo profilno sliko
    } catch (err) {                                                          // 👈 Če ob shranjevanju slike pride do napake vrnemo kodo 500 
        return res.status(500).json({ 
            message: 'Error when creating photo',
            error: err
        });
    }
},
```

* **createRestaurantPhoto** - shrani sliko restavracije

```js
createRestaurantPhoto: async function (req, res) {
    try {
        var newPhoto = new PhotoModel({
            imagePath : "/images/" + req.file.filename
        });

        newPhoto = await newPhoto.save();             c

        const restaurant = await RestaurantModel.findOne({_id: req.params.restaurantId});
                                                      // ☝️ Poiščemo restavracijo ki ji nastavljamo sliko
        if(restaurant.photo.toString() !== process.env.DEFAULT_RESTAURANT_PHOTO_ID) {
            const oldPhoto = await PhotoModel.findOneAndDelete({_id: restaurant.photo});
        }                                             // ☝️ Izbrišemo staro sliko restavracije
        restaurant.photo = newPhoto._id;
        await restaurant.save();                      // 👈 Posodobljeno restavracijo shranimo v bazo
        res.status(200).json(newPhoto);               // 👈 Če je vse v redu, vrnemo novo sliko restavracije
    } catch (err) {                                   // 👈 Če ob shranjevanju slike pride do napake vrnemo kodo 500 
        return res.status(500).json({
            message: 'Error when creating photo',
            error: err
        });
    }
},
```

* **update** - posodobi sliko

```js
update: function (req, res) {
    var id = req.params.id;                // 👈 Iz zahteve pridobi id slike, ki jo želimo spremeniti

    PhotoModel.findOne({_id: id}) 
    .then(photo => {
        if (!photo) {                      // 👈 Če taka slika ne obstaja vrnemo kodo 404
            return res.status(404).json({
                message: 'No such photo'
            });
        }

        photo.imagePath = req.body.imagePath ? req.body.imagePath : photo.imagePath;
        
        photo.save()                       // 👈 Sliko shranimo v bazo
        .then(photo => {                   // 👈 Če je vse v redu, vrnemo spremenjeno sliko
            return res.json(photo);
        })
        .catch(err => {                    // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when updating photo.',
                error: err
            });
        });
    })
    .catch(err => {                        // 👈 Če ob iskanju slike pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting photo',
            error: err
        });
    });
},
```

* **removeProfilePhoto** - odstrani profilno sliko uporabnika

```js
removeProfilePhoto: function (req, res) {
    var id = req.params.id;                           // 👈 Iz zahteve pridobi id slike, ki jo želimo izbrisati

    if(id !== process.env.DEFAULT_AVATAR_ID && id !== process.env.DEFAULT_RESTAURANT_PHOTO_ID) {
                                                      // ☝️ Če uporabnik nima privzete profilne slike
        PhotoModel.findOneAndDelete({ _id: id })      // 👈 Staro izbrišemo
        .then(photo => {  
            if (!photo) {                             // 👈 Če taka slika ne obstaja vrnemo kodo 404
                return res.status(404).json({
                    message: 'No such photo'
                });
            }
            UserModel.findOneAndUpdate({ profilePhoto: id }, { profilePhoto: process.env.DEFAULT_AVATAR_ID }, { new: true })
                                                      // ☝️ Uporabniku nastavimo privzeto profilno sliko
            .then(() => {
                return res.status(204).json();
            })
            .catch(err => {                           // ☝️ Če ob posodablanju uporabnika pride do napake vrnemo kodo 500
                return res.status(500).json({
                    message: "Error when updating user's profile photo after deletion",
                    error: err
                });
            });
        })
        .catch(err => {                               // ☝️ Če ob brisanju slike pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when deleting the photo.',
                error: err
            });
        })
    }
},
```

* **removeRestaurantPhoto** - odstrani sliko restavracije

```js
removeRestaurantPhoto: function (req, res) {
    var id = req.params.id;                         // 👈 Iz zahteve pridobi id slike, ki jo želimo izbrisati

    if(id !== process.env.DEFAULT_AVATAR_ID && id !== process.env.DEFAULT_RESTAURANT_PHOTO_ID) {
                                                    // ☝️ Če uporabnik nima privzete profilne slike
        PhotoModel.findOneAndDelete({ _id: id })    // 👈 Staro izbrišemo 
        .then(photo => {
            if (!photo) {                           // 👈 Če taka slika ne obstaja vrnemo kodo 404
                return res.status(404).json({
                    message: 'No such photo'
                });
            }

            RestaurantModel.findOneAndUpdate({ photo: id }, { photo: process.env.DEFAULT_RESTAURANT_PHOTO_ID }, { new: true })
                                                    // ☝️ Restavraciji nastavimo privzeto sliko
            .then(() => {
                return res.status(204).json();
            })
            .catch(err => {                         // 👈 Če ob posodablanju restavracije pride do napake vrnemo kodo 500
                return res.status(500).json({
                    message: "Error when updating restaurants's photo after deletion",
                    error: err
                });
            });
        })
        .catch(err => {                             // 👈 Če ob brisanju slike pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when deleting the photo.',
                error: err
            });
        })
    }
}
```

---

## Kot uporabnik želim oceniti restavracijo od 1-5 [[DD-55]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-55)

Posodobimo datoteko **restaurantModel.js** tako, da dodamo lastnost **ratings**, ki predstavlja polje objektov.

```js
'ratings': {
	type: [{
		user: { type: mongoose.Schema.Types.ObjectId, ref: 'user', required: true }, 
                                                        // ☝️ uporabnik - id uporabnika, ki je podal oceno
		score: {                                // 👈 ocena - celo število med 1 in 5
			type: Number, 
			required: true,
			min: 1, max: 5,
			validate : {
				validator : Number.isInteger,
				message   : '{VALUE} is not an integer value'
			}  
		}
	}],
	required: true,
	default : []                                    // 👈 privzeto prazno polje
},
```

Dodamo pa tudi virtualno metodo **averageRating**, ki izračuna povprečno oceno restavracije.

```js
restaurantSchema.virtual('averageRating').get(function() {
    if (this.ratings.length === 0) {
        return 0;
    }
    
    var avgScore = 0;
    for(let rating of this.ratings) {
        avgScore += rating.score;
    }
    avgScore /= this.ratings.length;
    avgScore = Math.round(avgScore * 10) / 10; // Round to one decimal place
    return avgScore;
});
```

V datoteko **restaurantController.js** dodamo novo funkcijo **rate**, ki doda oceno restavraciji.


```js
rate: function (req, res) {
    var id = req.params.id;                      // 👈 Iz zahteve pridobi id restavracije, ki jo želimo oceniti
    var score = req.query.score;                 // 👈 Iz zahteve pridobi oceno

    RestaurantModel.findOne({_id: id})           // 👈 Poišče dano restavracijo
    .then(restaurant => {
        if (!restaurant) {                       // 👈 Če taka restavracija ne obstaja vrne kodo 404
            return res.status(404).json({
                message: 'No such restaurant'
            });
        }

        const ratingIndex = restaurant.ratings.findIndex(rating => rating.user.toString() === req.user._id);

        if (ratingIndex !== -1) {                // 👈 Če je ta uporabnik že ocenil to restavracijo
            restaurant.ratings[ratingIndex].score = Number(score);
        } else {                                 // ☝️ Prepiše staro oceno
            restaurant.ratings.push({            // 👈 Drugače doda novo oceno
                user: req.user._id,
                score: Number(score)
            });
        }
        
        restaurant.save()                        // 👈 posodobljeno restavracijo shranimo v bazo
        .then(restaurant => {
            return res.json(restaurant);         // 👈 Če je vse v redu vrnemo posodobljeno restavracijo
        })
        .catch(err => {                          // 👈 Če ob shranjevanju pride do napake vrnemo kodo 500
            return res.status(500).json({
                message: 'Error when rating restaurant.',
                error: err
            });
        });
    })
    .catch(err => {                             // 👈 Če ob iskanju restavracije pride do napake vrnemo kodo 500
        return res.status(500).json({
            message: 'Error when getting restaurant',
            error: err
        });
    });
},
```

Posodobimo tudi datoteko **restaurantRoutes.js** tako, da dodamo novo pot za ocenjevanje.

```js
router.post('/:id/rate', JWTAuthenticate, restaurantController.rate);
```

---

## Kot uporabnik želim restavracije filtrirati glede na ceno obroka ali oceno [[DD-54]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-54)

V datoteki **restaurantController.js** posodobimo funkcijo **list**, tako da ji dodamo poizvedbeni parameter **sort**, ki določa vrstni red restavracij, ki jih funkcija vrne.

```js
list: function (req, res) {
    var sort = {};
    if(req.query.sortBy) {                   // 👈 Če poizvedba vključuje poizvedbeni parameter sortBy
        if(req.query.sortBy === 'lowest-price-first') {
            sort.mealSurcharge = 1;          // ☝️ Nastavi prioriteto restavracijam z nižjo ceno obroka
        } else if (req.query.sortBy === 'highest-price-first') {
            sort.mealSurcharge = -1;         // ☝️ Nastavi prioriteto restavracijam z višjo ceno obroka
        }
    }
    RestaurantModel.find(filter)
    .sort(sort)                              // 👈 Sortiraj glede na prioriteto
    //...
    .then(restaurants => {
        if (req.query.sortBy === 'lowest-rated-first') {
            restaurants.sort((a, b) => {     // ☝️ Daj prioriteto restavracijam z nižjo oceno
                return a.averageRating - b.averageRating;
        })} 
        else if (req.query.sortBy === 'highest-rated-first') {
            restaurants.sort((a, b) => {     // ☝️ Daj prioriteto restavracijam z višjo oceno
                return b.averageRating - a.averageRating;
            }
        )}

        return res.json(restaurants);
    //...
},
```

---

## Kot uporabnik se želim prijaviti [[DD-52]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-52)

Posodobimo model uporabnika tako, da dodamo statično metodo **authenticate**, s katero preverimo, ali se vneseno geslo in geslo v bazi (ki je zašifrirano) ujemata.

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

V datoteko **userRoutes.js** dodamo novo pot:

```js
router.post('/login', userController.login);
```

Nazadnje pa v datoteko **userController.js** dodamo funkcijo **login**, ki omogoča uporabniku prijavo

```js
login: function(req, res, next){
    UserModel.authenticate(req.body.username, req.body.password, function(err, user){ 
                                               // ☝️ Preverimo ali se uporabniško ime in geslo ujemata
        if(err || !user){                      // 👈 Če se ne, vrnemo kodo 401                                            
            var err = new Error('Wrong username or password');
            err.status = 401;
            return next(err);
        }

        return res.status(200).json(user);     // 👈 Če je vse v redu vrnemo prijavlenega uporabnika
    });
},
```

---

## Avtentikacija prijave (JWT) [[DD-53]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-53)

### Ob prijavi naj se ustvari JWT žeton, ki se pošilja kot piškotek "token" [[DD-294]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-294)

Najprej moramo v projekt dodati modul [**jsonwebtoken**](**https://www.npmjs.com/package/jsonwebtoken), ki omogoča avtentikacijo. To storimo z ukazom 

`npm install jsonwebtoken`

```json
"jsonwebtoken": "^9.0.2",
```

V datoteki **userController.js** posodobimo funkciji **login** tako, da ustvarimo JWT žeton (z življenjsko dobo 1 ura), ki se uporablja za avtentikacijo uporabnika.

```js
login: function(req, res, next){
    UserModel.authenticate(req.body.username, req.body.password, function(err, user){
        //...

        const token = jwt.sign(user.toJSON(), process.env.JWT_SECRET, { expiresIn: '1h' })
                                              // ☝️ V žeton shranimo podatke uporabnika 
        res.cookie("token", token, {          // 👈 Žeton pošljemo kot piškotek - token
            httpOnly: true,
            maxAge: 3600000 // 1 hour in milliseconds
            });
            
            return res.status(200).json(user);
    });
},

Posodobimo tudi funkcijo **logout**

logout: function(req, res, next){
    res.clearCookie('token');  // 👈 odstranimo piškotek token
    return res.status(200).json({ message: 'Logged out successfully' });
}
```

### Dodaj middleware, ki preveri pristnost uporabnika preko JWT žetona [[DD-295]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-295)

V direktoriju **backend** ustvarimo nov direktorij **middleware**, ki bo služil kot direktorij za vmesno programsko opremo spletne storitve. V njem ustvarimo datoteko **CookieJWTAuth.js**

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/84ab8727-e57a-4d0c-bc2c-25198a351058)

Vanjo dodamo funkcijo **cookieJWTAuth**, ki jo tudi izvozimo.

```js
const jwt = require("jsonwebtoken");                              // 👈 Vključimo modul JWT

function cookieJWTAuth(req, res, next){
    const token = req.cookies.token;                              // 👈 Iz piškotkov zahteve pridobimo token
    if(!token) {                                                  // 👈 Če token ne obstaja vrnemo kodo 404
        return res.status(404).json({ "error": "No token provided" });
    }

    try {
        const user = jwt.verify(token, process.env.JWT_SECRET);   // 👈 Preverimo ali gre za veljavni žeton
        req.user = user;                                          // 👈 Če je vse v redu shranimo uporabnika v user
        next();                                                   // 👈 In nadaljujemo
    } catch (err) {                                               // 👈 Če pride do napake vrnemo kodo 403
        res.clearCookie("token");
        return res.status(403).json({ "error": "Invalid token" });
    }
}

module.exports = cookieJWTAuth;                                   // 👈 Izvozimo funkcijo cookieJWTAuth
```

---

## Več uporabnikov lahko ima enako uporabniško ime [[DD-221]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-221)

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

# Spletni Vmesnik

## Generiranje REACT frontenda [[DD-157]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-157)

React frontend (ki uporablja typescript) ustvarimo z ukazom `npx create-react-app frontend --template typescript`.

Dobimo direktorij **frontend**, ki med drugim vsebuje direktorij **src** v katerega dodajamo komponente.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/1ad66deb-2d5c-4de0-8bf3-5984560b1320)

Glavni del aplikacije predstavlja komponenta **App.tsx**.

Podobno kot na zalednem delu, imamo tudi tukaj datoteko **package.json**, ki predstavlja odvisnosti projekta.

```json
{
  "name": "frontend",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-scripts": "5.0.1",
    "sass": "^1.77.2",
    "typescript": "^4.9.5",
    "web-vitals": "^2.1.4"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
}
```

---

## Ustvari landing page [[DD-172]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-172)

V direktorij **src** dodamo direktorij **pages**, v katerem bodo shranjene komponente, ki predstavljajo različne strani aplikacije.

Vanj dodamo direktorij **LandingPage**, ki vsebuje datoteki **LandingPage.tsx** (komponenta) in **LandingPage.module.sccs** (stili).

```js
function LandingPage() {
return (
        <div className={styles['container']}>
            <section className={styles['first']}>
                <div className={styles['logo-text']}>
                    <Reveal direction='left'>
                        <h1>Študentska</h1>
                    </Reveal>
                    <Reveal direction='left' delay={0.3}>
                        <h1 className={styles["second-header"]}>Prehrana</h1>
                    </Reveal>
                </div>
                <div className={styles['image-container']}>
                    <Reveal direction='right' delay={0.15}>
                        <img src="/images/salad-bowl.png" alt="Skleda"/>
                    </Reveal>
                </div>
                <div className={styles['wave']}>
                    <svg data-name="Layer 1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none">
                        <path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19- 
                        17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V0H0V27.35A600.21,600.21,0,0,0,321.39,56.44Z" 
                        className={styles["shape-fill"]}/>
                    </svg>
                </div>
            </section>
            <section className={styles['news']}>
                <Reveal direction='left' duration={0.6} delay={0.2}>
                    <h1>Novice</h1>
                </Reveal>
                {/* <Reveal direction='left' duration={0.6} delay={0.4}> */}
                    <Carousel slides={[<NewsCard/>, <NewsCard/>, <NewsCard/>, <NewsCard/>, <NewsCard/>, <NewsCard/>]} options={OPTIONS} />
            </section>
        </div>
    )
}
``` 
Stran sestavlja napis **Študentska prehrana** in slika solatne sklede, ki kadar je širina ekrana manj kot 650px izgine.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/034ade09-18bd-4c3b-9787-a68e046c0f5b)

Če se pomaknemo po strani dol, vidimo sekcijo **Novice**, kjer so prikazane vse novice, ki so jih objavili administratorji.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/0570bf18-3217-4b6c-90bf-540c4560cfeb)

---

## Kot uporabnik se želim po strani premikati s pomočjo navigacijske vrstice [[DD-158]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-158)

V direktorij **components** dodamo direktorij **Navbar**, ki vsebuje datoteki **Navbar.tsx** (komponenta) in **Navbar.module.sccs** (stili).

Komponenta je sestavljena iz glavnega dela z razredom **navbar**. Na levi strani imamo **logo strani** in **napis** "Študentska Prehrana". Na sredini navigacijske vrstice imamo gumbe **Domov**, **Restavracije** in **Zemljevid**, ki omogočajo navigacijo po strani. Na desni strani pa najdemo gumb prijava. Kadar je uporabnik prijavljen pa na njegovem mestu vidimo sliko uporabnika in njegovo uporabniško ime. Ob kliku na ime (ali sliko) se pomaknemo na profil uporabnika.

```js
<nav className={styles['navbar']}>
    <div className={styles['left']}>
        <div className={styles['logo-link']}>
            <Link to="/">
                <div className={styles['logo']}>
                    <img className={styles['logo-image']} src="/images/salad-white.png" alt="logo"/>    
                    <div className={styles['logo-text']}>
                        <h1>Študentska</h1>
                        <h1>prehrana</h1>
                    </div>
                </div>
            </Link>
        </div>
    </div>
    <ul className={styles['nav-buttons']}>
        <NavLink 
            to="/" 
            className={({ isActive }) => isActive ? styles['active'] : ''}
        >
            <li>
                <h2>
                    <i className="fa-solid fa-house"/>
                    <span className={styles['nav-text']}>Domov</span>
                </h2>
            </li>
        </NavLink>
        <NavLink 
            to="/restaurants" 
            className={({ isActive }) => isActive ? styles['active'] : ''}
        >
            <li>
                <h2>
                    <i className="fa-solid fa-utensils"/>
                    <span className={styles['nav-text']}>Restavracije</span>
                </h2>
            </li>
        </NavLink>
        <NavLink 
            to="/map" 
            className={({ isActive }) => isActive ? styles['active'] : ''}
        >
            <li>
                <h2>
                    <i className="fa-solid fa-map-location-dot"/>
                    <span className={styles['nav-text']}>Zemljevid</span>
                </h2>
            </li>
        </NavLink>
    </ul>
    <div className={styles['user']}>
        {userContext.user ?
            <div className={styles['user-profile']}>
                <div className={styles['image-username']} onClick={() => navigate('/myProfile')}>
                    <img src={`http://${process.env.REACT_APP_URL}:3001${userContext.user.profilePhoto.imagePath}`} alt="Avatar"/>
                    <h2>{userContext.user.username}</h2>
                </div>
                <motion.div
                    whileHover={{scale: 1.05}}
                    whileTap={{ scale: 0.9 }}
                    className={styles['logout-container-top']}
                    onClick={() => {userContext.setUserContext(null); navigate('/')}}
                >
                    <i className="fa-solid fa-right-from-bracket"/>
                </motion.div>    
            </div>
        :
            <Button type="secondary" onClick={openAuthenticate}>Prijava</Button>
        }
    </div>
</nav>
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/f950b22f-2de7-49c0-883b-44333144e2b2)

Ko ekran doseže širino 650px ali manj, gumbi za navigacijo izginejo in se v desnem kotu pojavi gumb, ki odpre stransko navigacijsko vrstico. Tukaj se postavitev vrstice obrne iz vrstice v stolpec.

```js
<div className={styles['mobile-top-buffer']}>
    <img className={styles['mobile-logo-image']} src="/images/salad.png" alt="logo"/>
</div>
<div className={styles['mobile-buttons']}>
    <div className={styles['mobile-top']}>
        <ul className={styles['top']}>
            <NavLink 
                to="/" 
                className={({ isActive }) => isActive ? styles['active'] : ''}
                onClick={closeMenu}
            >
                <li>
                    <h2>
                    <i className="fa-solid fa-house"/>
                    <span className={styles['mobile-nav-text']}>Domov</span>
                    </h2>
                </li>
            </NavLink>
            <NavLink 
                to="/restaurants" 
                className={({ isActive }) => isActive ? styles['active'] : ''}
                onClick={closeMenu}
            >
                <li>
                    <h2>
                    <i className="fa-solid fa-utensils"/>
                    <span className={styles['mobile-nav-text']}>Restavracije</span>
                    </h2>
                </li>
            </NavLink>
            <NavLink 
                to="/map" 
                className={({ isActive }) => isActive ? styles['active'] : ''}
                onClick={closeMenu}
            >
                <li>
                    <h2>
                    <i className="fa-solid fa-map-location-dot"/>
                    <span className={styles['mobile-nav-text']}>Zemljevid</span>
                    </h2>
                </li>
            </NavLink>
        </ul>
    </div>
    <div className={styles['bottom']}>
        {userContext.user ?
            <div className={styles['user-profile']}>
                <div className={styles['username-photo']} onClick={() => {navigate('/myProfile'); closeMenu();}}>
                    <img src={`http://${process.env.REACT_APP_URL}:3001${userContext.user.profilePhoto.imagePath}`} alt="Avatar"/>
                    <h2>{userContext.user.username}</h2>    
                </div>
                <motion.div
                    whileHover={{scale: 1.05}}
                    whileTap={{ scale: 0.9 }}
                    className={styles['logout-container']}
                    onClick={() => {userContext.setUserContext(null); ; navigate('/'); }}
                >
                    <i className="fa-solid fa-right-from-bracket"/>
                </motion.div>
            </div>
        :
        <Link to="/login" onClick={closeMenu}>
            <Button type="primary" width={"200px"} onClick={openAuthenticate}>Prijava</Button>
        </Link>
        }
    </div>
</div>
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/9b32ed95-d3c9-4211-931f-7db809814dd7)

---

## Kot uporabnik želim videti seznam restavracij [[DD-173]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-173)

V direktorij **pages** dodamo direktorij **Restaurants**, ki vsebuje datoteki **Restaurants.tsx** (komponenta) in **Restaurants.module.sccs** (stili).

Komponenta je sestavljena iz iskalne vrstice in stolpca, ki vsebuje restavracije. Ko vpišemo ime restavracije se ta pridobi iz spletne storitve s pomočjo useEffect kljuke.

```js
useEffect(() => {
    let params = {};
    if (sortBy) {
        params = {
            ...params,
            sortBy: sortBy
        };
    }
    if (searchBy) {
        params = {
            ...params,
            name: searchBy
        };
    }
    getApiCall(`http://${process.env.REACT_APP_URL}:3001/restaurants`, params)
    .then(data =>  { setRetaurants(data)})
    .catch(error => console.log(error))
}, [sortBy, searchBy]);
```

Za vsako restavracijo v polju restavracij, ki ga dobimo iz storitve, prikažemo komponento **RestaurantCard**, ki ji podamo **lastnost** (prop) - dano restavracijo

```js
<div className={styles['container']}>
    <div className={styles['search-bar']}>
        <input 
            type='text' 
            placeholder='Išči po imenu'
            onKeyUp={(event) => {
                debouncedSetSearchBy(event.currentTarget.value);
        }}/>
    </div>
    <div className={styles['main-content']}>
        <div className={styles['restaurants']}>
            {restaurants && restaurants.map((restaurant, index) => (
                 <RestaurantCard restaurant={restaurant} key={restaurant.id}/>
            ))}
        </div>
    </div>
</div>
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/d2d1fcd2-d30e-4aa8-b46b-c832910d3fbf)

Komponenta **RestaurantCard.tsx** vsebuje **sliko restavracije** na levi strani. Na desni strani imamo **ime restavracije**, **ceno obroka** in **oceno**. Ko se z miško premaknemo na komponento se slika pribljiža. Ob kliku na komponento se pomaknemo na stran restavracije, kjer najdemo še ostale podatke o njej. Če restavracija ni ocenjena, so zvezdice, ki oceno prikazujejo obarvane sivo, v nasprotnem primeru, pa s temno rdečo barvo. Če miško postavimo preko zvezdic, se pokaže ocena v obliki številke.

```js
<div className={styles['container']} onClick={() => navigate(`/restaurant/${restaurant.id}`)}>
    <div className={styles['image-container']}>
        <img src={`http://${process.env.REACT_APP_URL}:3001${restaurant.photo.imagePath}`} alt="Restavracija"/>
    </div>
    <div className={styles['other']}>
        <div className={styles['text-container']}>
            <div className={styles['name']}>
                <h1>{restaurant.name}</h1>
            </div>
            <div className={styles['meal-price']}>
                cena obroka: {restaurant.mealPrice} €
            </div>
            <div className={styles['meal-surcharge']}>
                doplačilo: {restaurant.mealSurcharge} €
            </div>
        </div>
        <div className={styles['bottom']}>
            <div className={styles['stars-container']} style={{ '--partial-percentage': `${(restaurant.averageRating % 1 * 100)}%` } as 
            React.CSSProperties}>
                {Array.from({ length: 5 }).map((_, index) => (
                    <div key={index}>
                        {restaurant.averageRating === 0 ?
                            <i className='fa-solid fa-star'/>
                        :
                            <i
                                className={`fa-solid fa-star ${restaurant.averageRating >= (index + 1) ? styles['checked'] : ( (((index + 1) - 
                                restaurant.averageRating) >= 1 ) ? styles['un-checked'] : styles['partialy-checked'] )}`}
                            />
                        }
                    </div>
                ))}
                <span className={styles['tooltip-text']}>
                    {restaurant.ratings.length === 0 ?
                        'Neocenjeno'
                    :
                        <>{restaurant.averageRating.toFixed(1)}<i className='fa-solid fa-star'/></>
                    }
                </span>
            </div>
            <div>
                {restaurant.ratings.length === 0 ?
                        null
                    :
                    <div className={styles['rating-count']}>
                        {restaurant.ratings.length}x
                    </div>
                }
            </div>
        </div>
    </div>
</div>
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/5c16dfe8-7e4a-4b08-94c4-f854eaa27f35)

---

## Kot uporabnik želim videti podrobne podatke o restavraciji [[DD-174]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-174)

V direktorij **pages** dodamo direktorij **Restaurant**, ki vsebuje datoteki **Restaurant.tsx** (komponenta) in **Restaurant.module.sccs** (stili).

Komponenta je sestavljena iz iskalne vrstice in stolpca, ki vsebuje restavracije. Ob nalaganju komponente se podatki o restavraciji pridobijo iz spletne storitve s pomočjo useEffect kljuke.

```js
useEffect(() => {
    getApiCall(`http://${process.env.REACT_APP_URL}:3001/restaurants/${id}`)
    .then(data => {
        const userRating = data.ratings.find(rating => rating.user === userContext.user?.id);
        if (userRating) {
            setMyRating(userRating.score);
        }
        setRestaurant(data);
    })
    .catch(error => console.log(error))
}, [triggerEffect]);
```

Komponenta **Restaurant.tsx** vsebuje **sliko restavracije** na levi zgornji strani. Na desno od slike imamo **ime restavracije**, **naslov**. Pod njima je **povprečna ocena restavracije** prikazana z zvezdicami. Pod sliko je izpisan delovni čas desno pa najdemo **menije**. Pod delovnim časom je statistika ocen, kje lahko vidimo, koliko uporabnikov je ocenilo restavracijo z določeno oceno (1-5). Če je uporabnik, prijavljen lahko, restavracijo tudi oceni.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/ef16c31b-930e-44e6-b9f7-1bf6d47bff41)

---

## Kot uporabnik želim restavracije filtrirati, glede na ceno obroka ali oceno [[DD-201]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-201)

Komponento **Restaurants.jsx** posodobimo tako, da dodamo na desno od stolpca z restavracijami okno, ki vsebuje 4 gumbe: **Najcenejše najprej**, **Najdražje najprej**, **Najboljša ocena najprej**, **Najslabša ocena najprej**. Ob spremembi stanja teh gumbov se na spletno storitev pošlje nova zahteva, ki vsebuje poizvedbeni parameter **sortBy**. Ko se pridobi odgovor, se komponenta ponovno naloži.

```js
<div className={styles['filter-container']}>
    <div className={styles['filters']}>
        <h2>Sortiraj:</h2>
        <div>
            Najcenejše najprej:
            <div className={styles['switch-container']}>
                <label className={styles['switch']}>
                    <input 
                        type="checkbox" 
                        checked={sortBy === 'lowest-price-first'}
                        onChange={(e) => { e.target.checked ? setSortBy('lowest-price-first') : setSortBy(null)}} 
                    />
                    <span className={`${styles['slider']} ${styles['round']}`}/>
                </label>
            </div>
        </div>
        <div>
            Najdražje najprej:
            <div className={styles['switch-container']}>
                <label className={styles['switch']}>
                    <input 
                        type="checkbox" 
                        checked={sortBy === 'highest-price-first'}
                        onChange={(e) => { e.target.checked ? setSortBy('highest-price-first') : setSortBy(null)}} 
                    />
                    <span className={`${styles['slider']} ${styles['round']}`}/>
                </label>
            </div>
        </div>
        <div>
            Najboljša ocena najprej:
            <div className={styles['switch-container']}>
                <label className={styles['switch']}>
                    <input 
                        type="checkbox" 
                        checked={sortBy === 'highest-rated-first'}
                        onChange={(e) => { e.target.checked ? setSortBy('highest-rated-first') : setSortBy(null)}} 
                    />
                    <span className={`${styles['slider']} ${styles['round']}`}/>
                </label>
            </div>
        </div>
        <div>
            Najslabša ocena najprej:
            <div className={styles['switch-container']}>
                <label className={styles['switch']}>
                    <input 
                        type="checkbox" 
                        checked={sortBy === 'lowest-rated-first'}
                        onChange={(e) => { e.target.checked ? setSortBy('lowest-rated-first') : setSortBy(null)}} 
                    />
                    <span className={`${styles['slider']} ${styles['round']}`}/>
                </label>
            </div>
        </div>
    </div>
</div>
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/76a39a50-a83f-4607-a53a-a8f139697ebd)

---

## Kot lastnik restavracije si želim dodati svojo restavracijo [[DD-233]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-233)

V direktorij **pages** dodamo direktorij **AddRestaurant**, ki vsebuje datoteki **AddRestaurant.tsx** (komponenta) in **AddRestaurant.module.sccs** (stili).

Komponenta je sestavljena iz polja za **ime restavracije**, **naslov**, **ceno obroka**, **doplačilo** in polj za **delovni čaš**. Ob pritisku na gumb dodaj restavracijo, se na zaledni del pošlje post zahteva, ki restavracijo doda v bazo. Če je dodajanje restavracije neuspešno, se izpiše opozorilo v nasprotnem primeru, pa nas preusmeri na stran nove restavracije.

```js
async function PostRestaurant(e){
    e.preventDefault();

    const restaurant = {
        name: name,
        address: address,
        mealPrice: mealPrice,
        mealSurcharge: surchargePrice,
        workingHours: timeSlots
    }

    try {

        const data = await postApiCall(`http://${process.env.REACT_APP_URL}:3001/restaurants`, restaurant)

        if(data._id !== undefined){
            navigate('/restaurant/' + data._id)
        } else {
            setName("");
            setAddress("");
            setMealPrice(0);
            setSurchargePrice(0);
            setError("Nekje je prišlo do napake");
        }
    } catch (error) {
        if (axios.isAxiosError(error)) {
            setError("Nekje je prišlo do napake");
        }
    }
}
```

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/c56e72ec-9fb5-48ef-ba63-18570d27b1c5)











