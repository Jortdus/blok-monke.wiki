## What is error handling
Error handling refers to the response and recovery procedures from error conditions present in a software application. In other words, it is the process comprised of anticipation, detection and resolution of application errors, programming errors or communication errors. Error handling helps in maintaining the normal flow of program execution. In fact, many applications face numerous design challenges when considering error-handling techniques.

As errors could be fatal, error handling is one of the crucial areas for application designers and developers, regardless of the application developed or programming languages used. In worst-case scenarios, the error handling mechanisms force the application to log the user off and shut down the system.

There are three different types of errors in programming:
* Syntax Errors
* Runtime Errors
* Logical Errors

### Syntax Errors
Syntax errors, also called parsing errors, occur at compile time in traditional programming languages and at interpret time in JavaScript.

For example, the following line causes a syntax error because it is missing a closing parenthesis.
```
<script type = "text/javascript">
   <!--
      window.print(;
   //-->
</script>
```
### Runtime Errors

Runtime errors, also called exceptions, occur during execution (after compilation/interpretation).

For example, the following line causes a runtime error because here the syntax is correct, but at runtime, it is trying to call a method that does not exist.
```
<script type = "text/javascript">
   <!--
      window.printme();
   //-->
</script>
```
Exceptions also affect the thread in which they occur, allowing other JavaScript threads to continue normal execution.

### Logical Errors
Logic errors can be the most difficult type of errors to track down. These errors are not the result of a syntax or runtime error. Instead, they occur when you make a mistake in the logic that drives your script and you do not get the result you expected.
You cannot catch those errors, because it depends on your business requirement what type of logic you want to put in your program.

## How do we use it in our website?
We have a landing page for error 404`s and error 505`s. A 404 error is to indicate that the browser was able to communicate with a given server, but the server could not find what was requested. The 500 Internal Server Error is a very general HTTP status code that means something has gone wrong on the web site's server but the server could not be more specific on what the exact problem is

For example if you search up ```http://localhost:5000/liked``` Then you wil land on the appropriate page.

![voorbeelderror](https://user-images.githubusercontent.com/43068118/112832482-ac4a2800-9095-11eb-9e91-39bbd294e9a5.png)

But if you search up ```http://localhost:5000/bruh``` You wil be redirected to the error page.

![voorbeelderror2](https://user-images.githubusercontent.com/43068118/112832488-ace2be80-9095-11eb-9c83-fe4bd910e0e4.png)

This is the code that redirects the error:
```
// 404 error handling
app.use(function (req, res, next) {
    res.status(404).render('layouts/error.ejs'), res.status(500).render('layouts/error.ejs')
})
```

## Bronnen

Better Error Handling In NodeJS With Error Classes. (z.d.). Smashing Magazine. Geraadpleegd op 29 maart 2021, van https://www.smashingmagazine.com/2020/08/error-handling-nodejs-error-classes/

PCMag. (z.d.). Definition of error handling. Geraadpleegd op 29 maart 2021, van https://www.pcmag.com/encyclopedia/term/error-handling#:%7E:text=0%2D9,users%20for%20resolving%20the%20problem.

Error Handling. (z.d.). Techopedia.Com. Geraadpleegd op 29 maart 2021, van https://www.techopedia.com/definition/16626/error-handling

HTTP 404. (z.d.). Wikipedia. Geraadpleegd op 29 maart 2021, van https://en.wikipedia.org/wiki/HTTP_404

What Is A 500 error - WestHost - WestHost Knowledgebase. (z.d.). 500. Geraadpleegd op 29 maart 2021, van https://www.westhost.com/knowledgebase/display/WES/What+Is+A+500+error#:%7E:text=The%20500%20Internal%20Server%20Error,what%20the%20exact%20problem%20is.