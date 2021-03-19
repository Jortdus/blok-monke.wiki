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

## Resources

Medlock, J. (2020, 29 juni). An Overview of MongoDB & Mongoose - Chingu. Medium. https://medium.com/chingu/an-overview-of-mongodb-mongoose-b980858a8994#:%7E:text=The%20three%20main%20advantages%20of,document%20properties%20and%20validating%20data.

Mongoose ODM v5.12.1. (z.d.). Mongoose. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/

Mongoose v5.12.1: Schemas. (z.d.). Mongoose Doc. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/docs/guide.html






