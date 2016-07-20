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