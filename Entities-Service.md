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
