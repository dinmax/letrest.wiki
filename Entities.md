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

See [Entities Service] (https://github.com/dinmax/letrest/wiki/Entities-Service)