**Express Router** - all the routing functionality without all the other aspects of an Express application.  
`const router = express.Router();`  
`// routes built`  
`app.use('/', router);`  
Can define more than one instance of express.Router() within an app.  
**Route Middleware**  
`router.use()` - can be used to define middleware that routes applied to a given instance of express.Router() will use. NOTE: Things happen in the order they are defined, routes defined before the middleware will not use it.  
 `.param()` - can be used to apply middleware to certain parameters (useful for validation)  
`next()` - passes request (and response?) on to the next function.  
**.route()**  
`app.route('/Iamaroute').get(//get functionality here).post(//post functionality here)`  
**Error Handling** - function signature _requires_ four parameters: (err, req, res, next) or else it will not be recognized as an error handling function.  