## Let Rest Entities

Defines the entities that are going to be exposed to the REST Api.

### Config

The entities files must be on the directory **config/letrest/entities/**, each file represents an single entity and the denomination must be **name.json**, where name is in lower case, with characters and '-' (slash).

### Format

The file format is a traditional JSON with some attributes.

Here is an example of a simple entity **tax.json**.

```json	
	{
	"name": "tax",
	"path": "/tax",
	"table": "tax",
	"weight": 0,
	"pk": "taxid",
	"fk":{},
	"mapping": [
		{
			"field": "taxid@tax",
			"attribute": "tax@taxid",
			"external": true
		},
		{
			"field": "name@tax",
			"attribute": "tax@name"
		},
		{
			"field": "taxtypeid@tax",
			"attribute": "tax@taxtypeid",
			"external": true
		}
	],
	"service": {
		"all": {},
		"get": {}
	},
	"schema": null
}
```
The objects handle by this entity will have the following format

```json
{
	"taxid": "1",
	"name": "IVA",
	"taxtypeid": "2"
}
```
### Entity Attributes

Below you will find the detail of each of the attributes to configure the entities for the platformwith examples.

#### name
Each entity will have a unique name mark as an attribute, is recommended that the name attribute be the same that of the file.

#### path
Path to access the defined entity and execute the services, it's also recommended that the matches the name of the file and the attribute name.

<!--R1 , it should have the syntax: /path/:variable/path1/ where you might have any numbers of paths an variables but it should end on the name of the entity as a thumb rule. For instance if we want to have a "call" entity we might use /accounts/:accountid/calls, please take note that it ends with the name of the entity this is not a obligation but it will make the syntax of the entity works semathically. -->

##### table
Indicates the table to be used to interact when the services are called.
The table will be used as the base for the queries and to this table the modifications will be performed.


#### pk
This field indicates the primary key of the entity (on the table) and is mandatory.
The importance of this field is presented when performing modifications or inserts services.

#### fk
It will define all the foreing keys that are related to this entity, this FK will have different behaviours depending on the configuration.
Basically each fk defines a relation with other tables when executing the services.

* **relation** field@table, determines the field and table of the FK to be used when the performing the join 
* **field** represents the field on the entity table which will used on the JOIN
* **type**  determines if the value used to insert or update should come from the OBJECT or from the URL.
* **value** value to be used to insert or update
* **jointype** determines the type of JOIN to use, default INNER
* **source** determines other table to do the JOIN, against **relation** table, insted of the entity table
* **alias** used to give the table on **relation** another name
* **comparator** comparator to use on the JOIN, defaul **=**
* **sql** extra field to use when using security on updates

<!--TODO complete sql-->


#### mapping



#### service	
Will define the type of services available for the entity.

<!--R2 if the attribute is not defined it will load all the framework services (ALL|GET|POST|PUT). It is always recommended to add the list of services due it will give you the ability to have a fine grained control over the services. *See service*
-->

Each of the service attributes will be on of the Let Rest services ALL | GET | POST | PUT. 
The posible attributes can change depending on the strategy *See Strategies*.

The common attributes are:

* **filter** if specified it will search on the URL request for the variables specified. This is very useful to filter information, which also will give you the security over your data. For instance if we take the prior example /accounts/:accountid/calls and we specified a filter call "accountid":":accountid" it will tell to the strategy that it has to filter the data using the variable :accountid on the strategy field accountid.
* **order** if specified it will allow to have orders over the ALL request, it will have the syntax "name":"strategy field". You can define n orders and use them combined. For instance if you are using a PosgresJSONStrategy and you want to order inside a JSON you should define it as: "fromOrder":"data->'from'". Taking the prior example the request my look: GET /accounts/1/calls/?ORDER=fromOrder.	
* **pre** (action) It is a external (module) function that will be executed before the actual sevice of the REST action. The parameter has the syntax 

```json
"pre": "message@PathToModule.js"
```
where message is the name of the function declared through the exports strategy, and PathToModule.js is the path and name of the JS file containing the method. The path is based from the base execution.

* **post** (action) It is a module function that will be executed after the succeded result of the call of the service. The parameter format is the same of **pre**

```json
"post": "control@SomeFile.js"
```  

The main idea of this actions is to add extra functionalities to the service, before or after it hits the actual service. IE: enriche the requestor the response, make validations, etc. 

The function for **pre** and **post**, have the same signature and always must return the service parameter or throw an error  to  stop the execution of the service.

```javascript
	exports.message=function(service) {
	    //Do your magic	
		try{
			//return te service
			return service
		}catch(e){
	    	//Or throw an error
			throw new Error('Something went wrong buddy');
		}
	}
```

If the functions returns a promisem the result of that promise must be the service parameter or a promise reject.

```javascript
	exports.message=function(service) {
	    //Do your promise of magic	
	    var promise = Q.defer();
	    
		SERVICE.then(function(res){	
			//return te service
        	promise.resolve(service);
	    }).catch(function(err){
	    	//reject the promise
	       promise.reject('Failed promises are made to be broken');
	    });
    return promise.promise;
	}
```

Even if the signature of both actions is the same, the difference resides in the attributes that the incoming **service** parameter has.

<!--R3 -->

In both **pre** and  **post** action the important attributes of the service are:

* **DB** it has the current connection with the database and is used to perform the select or modification.
* **SecurityController** its as object that gives the posibility to the user to reload the roles and exceptions if he perform a modification to them.
* **entity** the object containing the information form the entity of the server
* **mode** service to execute
* **req** the incomming message with all his information
* **res** the response to be emmited after the executionof the server.
* **arr** is only present on the post action, it has the information to be send as response of the service

The diference is that in the **post** action the res attribute has the response of the service, the selected or modified data, etc.


Here is an example of a post action that inserts the items of an invoice after it is created

```javascript
module.exports.insertItems = function(service){
	var LOG=require('uw-log').newInstance("insertItems \t")
	var UTIL = require('util')

	//simple query declaration
	var itemQy = "INSERT INTO invoiceitem (elementid,quantity,price,invoiceid) values (%s,%s,%s,%s);"
	var finalQy = ""

	//iterate each of the items 
	service.req.body.invoiceitems.forEach(function(item,key){
		//complete the query
		finalQy = finalQy + UTIL.format(itemQy,item.element.elementid,item.quantity,item.price,service.arr.invoiceid);
	})

	//use the BD connection provide by 'service', remember that on modification services it uses a transaction
	return service.DB.connection.query(finalQy).then(function(res){
		//always return te service
		return service;
	})
}

```