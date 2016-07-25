[toc]

# LetRest - "Added" Services

Beside the regular services wich each entity contains, LetRest permites the  posibility to include extra services for extra functionatilies, similiar to Java Servlets

ADD INFO sobre versiones y demas----
The services are a available from version 0.1.

----


## Basic configuration

Service are declared on JSON files inside the directory config -> letrest -> services, this directory must be on the same level as the entity and crud directories of the letrest configuration.
Inside the JSON file will be declare the information of a group services.

```
config
	|-- letrest
			|-- entities
			|-- crud
			...
			|-- services
					|-- service1.json
					|-- service2.json
```	

JSON service example

```json
{
	"name": "service_group",
	"config": {
		"service1": {...},
		"service2": {...}
	}
}

```

Where name is the **name** of a group of services and **config** contains each of the service available and the information/configuration.


## Service configuration

```json
"service1": {
			"name": "namefortheservice",
			"method": "get",
			"entry": "entryMethod",
			"file": "/dir/file.js",
			"path": "/path1",
			"weight": 0
		},
```
The information to configure a service is:

* **name** service name
* **path** to call or ejxecute the service, remember that the service mantain the prefix **/api/path** on the path
* **weight** wheight necessary to execute the service
* **method** type of rest service to request, to execute the service. The four basic methods are: GET, PUT, POST, DELETE and letrest also includes the method STATIC.


For the four basic methods the configuration also must include:

* **file** localization and name of the file that contains the javascript method that will be executed on the service call
* **entry** name of the javascript method to execute, the mothod must be exported inside the file to be available to be called


The static service allows access to a directory on the server and also to the files contained on that directory. When accesing the directory without specifying any file the service will show a simple list of the available files on the directory, for the moment the file are only available only for read.
To this kind of method only one attribute is necessary in the configuration:

* **directory** path to the directory, inside the server, that will be exposed by the service


## Javascript methods

The **services** of letrest expose a method to be available as a way to interact with the server.

Each service declared has three attributes:

* **req** the service request that arrives to the server
* **res** the response, of the server, to the service
* **next** a function to delegate or continue the operation on the server, in most cases it will not be used and can be ommited, but include it on the signature can avoid errors


The idea of this methods is to have access to the server information to operate, if neccessary the service will send paramters that will be on the request, the method will work with the information on the request and use the response to respond to the service.


There is basically two type of parameters:

* **req.query** these are the parameters that where send in the query string or URL after a question mark. ie: *../service1?param1=value1*
* **req.body** there represent the body of a service and it can include multiple attributes, to send a body on a rest service the POST or PUT service should be used.

The type of parameter and service used will depend on the on various factors: size of data, data sensitivity, complexity, etc.

After the work is done simply use the ***send()*** method of the response, to send a response to the service.

The response can be a message:

```javascript
res.send('My message');
return;
```

Or a more complex result, like an object containing the result.

```javascript
var result = {
	message: "this is a message",
	pitr: 3.14
}
		
res.send(result);
return;
```

Is important to call return after the ***res.send*** to be sure that nothing else is executed after answering the service.

If the method is performing asynchronous task, the ***res.send*** must be called on the last callback or after the last promise.


**IMPORTANT:** It's stronglly recommended (to undestand the detail and logic behind the services) to:

* see the documentation on express 4.X:  [https://expressjs.com/en/4x/api.html#router.route](https://expressjs.com/en/4x/api.html#router.route)
* Have a good undertanding of the REST and RESTful services.


In the section below are examples of services configuration and javascript methods implementation.



## Examples

For the examples all the configuration for the services will be on a same json file **examples.json**, on the directory explained on the first section.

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

Service **validation**, method ***infoSearch*** searchs for the total amount of invoices.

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

The information searched is for the current day, but the service also accepts a date paramater. The difference in this service is that the parameter is on the **body** of the request (that's why the REST method selected for this service is POST).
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
This will show the content of the directorr first level, to access any of the files add the name of the file on the end of the URL: `http://SERVER:PORT/api/expose/test1.txt`.

Is important to note that access a file will show its content, it will not lett dowload the files.



