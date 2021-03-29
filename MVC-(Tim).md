# MVC
MVC is short for Model, View, and Controller. And it's a great way to organize your code. It is super handy if you are going to work with a group, because you don't just put everything in 1 file, but split it up. Part of the code makes it look nice, other part holds the data and the last part has control over the functionalities.

## Model
The model part of MVC is about the data, so it is not about the user interface or the presentation. To understand this here is a small example:

If you want to create an application with a blog, it needs its own model because it contains its own data. This can be, for example, a name, a title and message. Below you have an example of this.

``` js
const blogSchema = new mongoose.Schema ({
  name: String,
  title: String,
  message: String
})

module.exports = mongoose.model ('blog', blogSchema)
```
A model can be connected to multiple views, so you can retrieve and display the information on different pages.

## Views
Views are the visual representation of the models. This is where the data will be stored, so for example the name of the blog, the title and the message. A view keeps an eye on the model and receives a kind of notification if something changes in the model, then the view also updates that data.

Users can interact with a view, so they can read and edit it. This allows the user to add, update or delete the data. In a templating engine like EJS it can look like this:

``` ejs
  <main id = "readblog">
    <h1> Reading blogs </h1>
    <ul>
      <% blogBase.forEach (function (theBlog) {%>
      <li>
        <h2> User: <% = theBlog.name%> </h2>
        <h3> Title: <% = theBlog.title%> </h3>
        <p> <% = theBlog.message%> </p>
        <form method = 'POST' action = "/ deleteBlog">
            <input id = "button" name = "deleteBlog" type = "hidden" value = "<% = theBlog._id%>">
            <button type = "submit" id = "submitbutton"> Delete </button>
        </form>
      </li>
      <%});%>
    </ul>
  </main>
```

Here `<% =%> ' is used to request and display data.

## Controllers
Controllers are like intermediaries between the models and views that update the models with the information provided by the user.

``` js
router.post ('/ deleteBlog', (req, res) => {
BlogRouter.findByIdAndDelete (req.body.deleteBlog) .then (result => {
console.log (result)
    setTimeout (function () {
        res.redirect ('/ readblog')
      },
      1000
    );
})
})
```
Here a blog is found in the view by an id, and then deleted.

## How did we use MVC?

We started with the folder structure, we have the model, views and route (controller) folders. Here we have put our files in the right place. If you work with this you will get as few conflicts as possible when merging because everyone has their own files. It is also well-organized because you know where to find something.

Example of our structure:

![image](https://user-images.githubusercontent.com/30145681/112824765-3771f080-908b-11eb-8c49-89a9641b746d.png)

Tip:
Start the project in an MVC. If you have to convert everything halfway through, it can be confusing what should be where. But working with MVC is super handy if you are going to work in a group, it is much less likely that someone overwrites and ruins something of you.

## Resources
_MVC: Model, View, Controller. (z.d.). Codecademy. Geraadpleegd op 29 maart 2021, van https://www.codecademy.com/articles/mvc_

_MVC Framework - Introduction - Tutorialspoint. (z.d.). Https://Www.Tutorialspoint.Com. Geraadpleegd op 29 maart 2021, van https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm_

_Osmani, A. (z.d.). Learning JavaScript Design Patterns. O’Reilly Online Learning. Geraadpleegd op 29 maart 2021, van https://www.oreilly.com/library/view/learning-javascript-design/9781449334840/ch10s02.html_

_javascript-mvc-todo-app. (z.d.). www.taniarascia.com. Geraadpleegd op 29 maart 2021, van https://www.taniarascia.com/javascript-mvc-todo-app/_