# LetRest - "Added" Services

Besides the regular services which each entity contains, LetRest permites the  possibility to include extra services for extra functionalities, similiar to Java Servlets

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

Where **name** is the **name** of a group of services and **config** contains each of the service available and the information/configuration.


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
* **path** to call or execute the service, remember that the service maintain the prefix **/api/path** on the path
* **weight** weight necessary to execute the service
* **method** type of rest service to request, to execute the service. The four basic methods are: GET, PUT, POST, DELETE and letrest also includes the method STATIC.


For the four basic methods the configuration also must include:

* **file** localization and name of the file that contains the javascript method that will be executed on the service call
* **entry** name of the javascript method to execute, the method must be exported inside the file to be available to be called


The static service allows access to a directory on the server and also to the files contained on that directory. When accesing the directory without specifying any file the service will show a simple list of the available files on the directory, for the moment the file are only available only for read.
To this kind of method only one attribute is necessary in the configuration:

* **directory** path to the directory, inside the server, that will be exposed by the service


## Javascript methods

The **services** of letrest expose a method to be available as a way to interact with the server.

Each service declared has three attributes:

* **req** the service request that arrives to the server
* **res** the response, of the server, to the service
* **next** a function to delegate or continue the operation on the server, in most cases it will not be used and can be omitted, but include it on the signature can avoid errors


The idea of this methods is to have access to the server information to operate, if necessary the service will send parameters that will be on the request, the method will work with the information on the request and use the response to respond to the service.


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
	pi: 3.14
}
		
res.send(result);
return;
```

Is important to call return after the ***res.send*** to be sure that nothing else is executed after answering the service.

If the method is performing asynchronous task, the ***res.send*** must be called on the last callback or after the last promise.


**IMPORTANT:** It's strongly recommended (to understand the detail and logic behind the services) to:

* see the documentation on express 4.X:  [https://expressjs.com/en/4x/api.html#router.route](https://expressjs.com/en/4x/api.html#router.route)
* Have a good understanding of the REST and RESTful services.
