## Examples

For the examples all the configuration for the services will be on a same JSON file **examples.json**, on the directory explained on the first section.

The complete JSON be:

```json
{
	"name": "examplesgroup",
	"config": {
		"validation": {
			"name": "validation",
			"method": "get",
			"entry": "simpleValidation",
			"file": "/services/examples.js",
			"path": "/validate",
			"weight": 1
		},
		"search": {
			"name": "search",
			"method": "post",
			"entry": "infoSearch",
			"file": "/services/examples.js",
			"path": "/info-search",
			"weight": 1
		},
		"expose": {
			"name": "expose",
			"method": "static",
			"directory": "/services/public",
			"path": "/expose",
			"weight": 10
		}
	}
}
	
```

All the javascript methods will be on the file **examples.js**

```
src
	|-- services
			|-- examples.js
```	

### Example 1 - Simple service

Service **validation**, method ***simpleValidation*** is a simple validation of an amount. 

Javascript 

```javascript
exports.simpleValidation = function(req,res,next){
    var LOG=require('uw-log').newInstance('Validate \t');
    LOG.info('Simple amount validator');
    // if the request contains the parameter
    if(req.query.to_validate){
        //control if the amount is valid
        var amount = Number(req.query.to_validate);
        if(amount>2 && amount< 10000){
            res.send({valid: true});
            return;
        } else {
            res.send({valid: false});
            return;
        }
    }
    //if the parameter expected doesn't appear, error
    LOG.error('Missing parameter');
    res.send({error:'Parameter not found'});
    return;
};
```

The call to the service should be to the  path one on the configuration, URL: `http://REST_SERVER:PORT/api/validate`, but the method expects the parameter **to_validate** from the query string. So the correct URL for the service should be  `http://REST_SERVER:PORT/api/validate?to_validate=<amount>`.  
If the parameter is not define the method returns an error and if the parameter is define the method will validate if the amount is correct.


### Example 2 - Database  usage

Service **validation**, method ***infoSearch*** searches for the total amount of invoices.

Javascript

```javascript
exports.infoSearch = function (req, res, next) {
  // configuration file to connect default DB
  var CONFIG = require('../../config/letrest/config.json');
  // use of the uw-db to easy make a connection to the DB
  var conn = require('uw-db').init().create(CONFIG.default_DB.name);
  // prepare query
  var invoiceQy = 'select coalesce(sum(total),0) as total from invoice where date = ';

  if (req.query.date) {
    //replace the parameter
    invoiceQy = require('util').format(invoiceQy + "'%s'", req.query.date);
  } else {
    invoiceQy = invoiceQy + 'current_date';
  }

  conn.open()
    .then(conn.query.bind(null, invoiceQy))
    .then(function (result) {
      //return result
      res.send(result.getLastResult().rows[0]);
      return;
    })
    .catch(function (err) {
      //respond error
      res.sendStatus(500);
      return;
    });
};
```

The information searched is for the current day, but the service also accepts a date parameter. The difference in this service is that the parameter is on the **body** of the request (that's why the REST method selected for this service is POST).
Note that as in the previous examples and in the explanation, the method returns the result or error making a **res.send**.

### Example 3 - Static service


Service **expose**, gives access to the directory **public** and its contents located on the server.
The example directory has the following structure

```
public
	|-- subdir
	|-- test1.txt
	|-- test2.txt
```	

To access to the directory a GET service must be performed to the configured path in this example: `http://SERVER:PORT/api/expose`.  
This will show the content of the directory first level, to access any of the files add the name of the file on the end of the URL: `http://SERVER:PORT/api/expose/test1.txt`.

Is important to note that access a file will show its content, it will not be available for download.



