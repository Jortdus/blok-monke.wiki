## Why choose Mongoose?

Mongoose is a Schema-based application. It includes built-in type casting, validation, query building, business logic hooks and more.
Mongoose translates documunents in a MongoDB database to objects in the program.

### A couple of advantages of using Mongoose:

* MongooseJS provides an abstraction layer on top of MongoDB that eliminates the need to use named collections.
* Models in Mongoose perform the bulk of the work of establishing up default values for document properties and validating data.
* Functions may be attached to Models in MongooseJS. This allows for seamless incorporation of new functionality.
* Queries use function chaining rather than embedded mnemonics which result in code that is more flexible and readable, therefore more maintainable as well.

Everything in Mongoose starts with a Schema. Each schema maps to a MongoDB collection and defines the shape of the documents within that collection.
```javascript

const persoonSchema = new mongoose.Schema({
    voornaam:String,
    achternaam:String,
    gamertag:String
})
```
The schema describes the attributes of the properties (aka fields) the application will manipulate. These attributes include such things as:
* Data type (e.g. String, Number, etc.).
* Whether or not it is required or optional.
* Is it’s value unique, meaning that the database is allowed to contain only one document with that value in that property.

## SchemaTypes

SchemaTypes are sort of configuration objects for a Mongoose model. A SchemaType is then a configuration object for an individual property. A SchemaType says what type a given path should have, whether it has any getters/setters, and what values are valid for that path.

```javascript
const schema = new Schema({ name: String });
schema.path('name') instanceof mongoose.SchemaType; // true
schema.path('name') instanceof mongoose.Schema.Types.String; // true
schema.path('name').instance; // 'String'

```
The following code are all valid SchemaTypes that you can use with Mongoose:
```javascript
const schema = new Schema({
  name:    String,
  binary:  Buffer,
  living:  Boolean,
  updated: { type: Date, default: Date.now },
  age:     { type: Number, min: 18, max: 65 },
  mixed:   Schema.Types.Mixed,
  _someId: Schema.Types.ObjectId,
  decimal: Schema.Types.Decimal128,
  array: [],
  ofString: [String],
  ofNumber: [Number],
  ofDates: [Date],
  ofBuffer: [Buffer],
  ofBoolean: [Boolean],
  ofMixed: [Schema.Types.Mixed],
  ofObjectId: [Schema.Types.ObjectId],
  ofArrays: [[]],
  ofArrayOfNumbers: [[Number]],
  nested: {
    stuff: { type: String, lowercase: true, trim: true }
  },
  map: Map,
  mapOfString: {
    type: Map,
    of: String
  }
})

// example use

const Thing = mongoose.model('Thing', schema);

const m = new Thing;
m.name = 'Statue of Liberty';
m.age = 125;
m.updated = new Date;
m.binary = Buffer.alloc(0);
m.living = false;
m.mixed = { any: { thing: 'i want' } };
m.markModified('mixed');
m._someId = new mongoose.Types.ObjectId;
m.array.push(1);
m.ofString.push("strings!");
m.ofNumber.unshift(1,2,3,4);
m.ofDates.addToSet(new Date);
m.ofBuffer.pop();
m.ofMixed = [1, [], 'three', { four: 5 }];
m.nested.stuff = 'good';
m.map = new Map([['key', 'value']]);
m.save(callback);

```
## Mongoose Queries

Mongoose has a different way of executing CRUD operations. These operations are executed with functions and each of these functions returns a mongoose query object.

A couple of examples of CRUD operation functions are:

```javascript
Model.findById()
Model.findByIdAndDelete()
Model.deleteOne()
Model.findOne()
Model.findOneAndDelete()
Model.updateOne()
```

And here an example of a CRUD operation fully executed:

```javascript
router.post('/deletePersoon', (req, res) => {
    Persoon.findByIdAndDelete(req.body.deletePersoon).then(result => {
      console.log(result)
    res.redirect('/liked')
  })
})
```

## Progress & Applying knowledge

We all agreed to work with Mongoose. That meant that i had to refractor my code because most of my code was written with the standard MongoClient progress in mind. 
For example: Because i worked individually first on my feature all the code wasnt very team friendly. There were no route's, i didn't use any model structure or MVC. This ofcourse wasn't gonna cut it when working in a team. One of the most important changes was to make sure all my code worked with routes. This ofcourse caused a lot of problems at first because my coded wasnt design for this kind of work at all.

The first thing i worked on was making sure i make connection with the db Mongoose style. Below you can find my old way of connecting to the DB:

```javascript
function main() {
  MongoClient
  // Hier wordt de URL gemaakt die MongoDB nodig heeft (met de gevoelige data uit de .env)
    .connect(`mongodb+srv://${MONGO_USER}:${MONGO_PASS}@${MONGO_URI}/${MONGO_DB}?retryWrites=true&w=majority`, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    })

    // Then is een promise, als de connectie er is wordt alles eronder uitgevoerd
    .then((connection) => {
      const app = express()
    
      // projecttech is de naam van mijn MongoDB database en personen is de naam van mijn collection
      const db = connection.db('projecttech')
      const personenCollection = db.collection('personen')

      // Hier wordt mijn templating engine aangeroepen + bodyparser
      app.set('view engine', 'ejs');
      app.set('views', path.join(__dirname, 'views'));
      app.use(bodyParser.urlencoded({extended: true}))
      app.use(express.static('static'))
  
      app.get('/', (req, res) => {
        res.render('pages/home.ejs', {profiel:persoon})
      })

      // Hier wordt alles uit de database gehaald zodat het op de /liked pagina weergegeven kan worden.
      app.get('/liked', (req, res) => {
        db.collection('personen').find().toArray()
        .then(results => {
          res.render('pages/liked.ejs', {
            personen: results,
            profiel: persoon,
          })
        })
      })
```
In my new version i tried to make it much cleaner. I made a model folder an in the model folder i made a file named db.js. in db.js 
i made the database connection and called the database connection with a single line in the server.js file. This instantly made the file more team friendly by 1. Cleaning the code from 20 lines to 1 and 2. If we all have the same structure when making a db connection this will avoid a lot of problems.
```javascript
const connectDB = require('./model/db.js')
// const SteamAPI = require('steamapi');
// const steam = new SteamAPI(process.env.STEAMAPI);
const User = require("./model/user.js")
const steamFetch = require("./route/steamFetch.js")
const profile = require("./route/profile.js")
const likeFeature = require("./route/likeFeature")

// call on db connection module
connectDB();

```

After making a database connection it was time to refractor my own code because it didnt work the Mongoose way. I made sure my function was routable and added a single line to the server.js: 

```javascript
app.use(likeFeature)
```

The refractoring progress was quite something because it meant rewriting a lot of my code. For example my post function went from: 
```javascript
app.post('/liked', (req, res) => {
        let likes;
        if (typeof req.body.personen === 'string') {
          likes = [req.body.personen]
        }
        // wanneer het wel een array is.
        else {
          likes = req.body.personen
        }
        const promises = likes.map( like => {
          // hier wordt alles in de database gezet.
          return personenCollection.insertOne({persoon:like})
        })
        Promise.all(promises) 
          .then(results => {
              res.redirect('/liked')
            })
            .catch(error => console.error(error))
    })
```

To this:

```javascript
router.post('/liked', (req, res) => {
    const persoon = new Persoon(req.body)
    persoon.save().then( () => {
      res.redirect('/liked')
    })
```
## Key points i took from learning mongoose
* The ability to edit everything inside a schema is top tier
* The code is much more understandable (Most of the time its less code then with MongoDB)
* Refactoring all my code actually helped me understand Node.js more in general (fixing errors and such)
* Although i haven't had to opportunity to use it in my project the ability to give SchemaTypes certain requirements is extremely handy 


```javascript
age:     { type: Number, min: 18, max: 65 },
```
## Resources

Medlock, J. (2020, 29 juni). An Overview of MongoDB & Mongoose - Chingu. Medium. https://medium.com/chingu/an-overview-of-mongodb-mongoose-b980858a8994#:%7E:text=The%20three%20main%20advantages%20of,document%20properties%20and%20validating%20data.

Mongoose ODM v5.12.1. (z.d.). Mongoose. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/

Mongoose v5.12.1: Schemas. (z.d.). Mongoose Doc. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/docs/guide.html






