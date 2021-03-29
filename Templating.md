## Ejs 

We chose EJS because we all worked with EJS individually and we were most comfortable with it.

We really like working with EJS because it reminds us a bit of PHP. It is clear and nice to use. Setting it up was simple and it works as it should work. 
It was also convenient that we all used EJS. There were few problems with merging with the .ejs pages.

EJS can be installed by putting `$ npm install ejs` in bash.

To use EJS you have to put this at the top of your javascript file:
``` js
let ejs = require('ejs');
app.set("view engine", "ejs")
app.set("views", path.join(__dirname, "views"))
```

If you want to show data in ejs you should use `<%= %>`, small example:
``` ejs
<% blog.forEach(function(theblog) { %>
  <%= theblog.title %> | <%= theblog.message %>
<% });%>
```

This way you can go through the database and show a list of the things in the database.