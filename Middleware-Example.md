# Middleware

Are functions that have access to the request object, the response object, and the next middleware function in the request-response cycle of the app.

They're used to modify the request and response objects for tasks like: parsing request bodies, adding response headers, etc.

**Example:**

`const express = require('express');
 const app = express();

 //Simple request time logger
 app.use(function(req, res, next){
   console.log("A new request received at " + Date.now());
   
  //This function call is very important. It tells that more processing is
  //required for the current request and is in the next middleware
  function/route handler.
   next();
});

app.listen(3000);` 
from: https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm

This example gets called for every request on the server.  Therefore, after every request, `A new request received at 1467267512545`, will appear in the console.

If the middleware ought to be restricted to a specific route, then add the route as the first argument in `app.use()`; like so:

`app.use('/things', function(req, res, next){
   console.log("A request for things received at " + Date.now());
   next();
});

// Route handler that sends the response
app.get('/things', function(req, res){
   res.send('Things');
});` 
from:  https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm

