## Why choose Mongoose?

Mongoose is a Schema-based application. It includes built-in type casting, validation, query building, business logic hooks and more.
Mongoose translates documunents in a MongoDB database to objects in the program.

### A couple of advantages of using Mongoose:

* MongooseJS provides an abstraction layer on top of MongoDB that eliminates the need to use named collections.
* Models in Mongoose perform the bulk of the work of establishing up default values for document properties and validating data.
* Functions may be attached to Models in MongooseJS. This allows for seamless incorporation of new functionality.
* Queries use function chaining rather than embedded mnemonics which result in code that is more flexible and readable, therefore more maintainable as well.

Mongoose uses schemas to model the data an application wishes to store and manipulate in MongoDb.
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


## Resources

Medlock, J. (2020, 29 juni). An Overview of MongoDB & Mongoose - Chingu. Medium. https://medium.com/chingu/an-overview-of-mongodb-mongoose-b980858a8994#:%7E:text=The%20three%20main%20advantages%20of,document%20properties%20and%20validating%20data.

Mongoose ODM v5.12.1. (z.d.). Mongoose. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/

Mongoose v5.12.1: Schemas. (z.d.). Mongoose Doc. Geraadpleegd op 19 maart 2021, van https://mongoosejs.com/docs/guide.html






