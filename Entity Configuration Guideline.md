In terms of Basyt, an **entity** is a special controller with create, read, update, delete, list, query, count and other custom actions bound to a data set.
Entities are generated with respect to configuration files. The minimal template for an entity configuration is as follows:

```js
var entity = {
	collection: {
        name: "collection_name",
        attributes: {}
    }
}
module.exports = entity;
```

Configuration above declares an entity without any defined attribute. Basyt will generate an entity with name of the file; and bind it to mongodb collection with name "collection_name". Of course this will not be a functional entity but will have create, read, delete, update, list, query, search and count actions.


## storage

**default:** `"mongodb"`

It defines the data storage type. Currently only **mongodb** is available. For any data storage type, its module is required to be installed for application.

```js
  entity.storage = "mongodb";
```

## depth

**default:** `2`

It defines the default depth of relations to be read when aentity instance is **deep** read.

```js
  entity.depth = 2;
```

## auth_levels

**default:**
```js
{
	'read': 'USER',
  'list': 'USER',
  'count': 'USER',
  'search': 'USER',
  'update': 'USER',
  'update_bulk': 'USER',
  'query': 'USER',
  'create': 'USER',
  'create_bulk': 'USER',
  'delete': 'USER',
  'delete_bulk': 'USER'
}
```
> Note: Useful if builtin user management is enabled.

It defines the authorization level to be required to access the corresponding action. By default, all actions has authorization level of 'USER'.

```js
  entity.auth_levels = {
		'create': 'ADMIN',
		'update': 'ADMIN',
		'read': 'USER'
	};
```

## interceptors

It defines the interceptors, functions to be invoked before the action, per action. Also there is a special property that _interceptors_ attribute may have, "all", for interceptors to be invoked before every action, including the custom actions, of the entity.

Properties of _interceptors_ attribute may take either function or array of function values.

These interceptors are exactly expressjs middleware functions. Hence their signature is as given in the example below for _query_ property.

```js
	entity.interceptors = {
		all: [functionA, functionB],
		update: functionC,
		query: function(req, res, next) {
			//req contains expressjs' request object
			//res contains expressjs' response object
			//next is the function to be called
			//to pass to interceptor function
			next();
		}
	}
```

Refer [Basyt Request Properties and Entity Actions](Request-Properties-and-Entity-Actions) for further information on implementing interceptors and actions.

## customActions

It accepts Object with custom action configurations as properties. Custom action configuration is same with the Controller action configuration. Please refer [Controller Configuration Guideline](Controller-Configuration-Guideline).

```js
	entity.customActions = {
		summary: {
			path: '/summary/:entity_id',
			auth_level: 'USER',
			action: function (req, res) {
				//implementation
				return res.json({success: true});
			}
		}
	}
```

## disable_(create|update|delete|query|list|count|search|create_bulk|update_bulk|delete_bulk)

**default values:**

* disable_create: `false`
* disable_update: `false`
* disable_delete: `false`
* disable_query: `false`
* disable_list: `false`
* disable_count: `false`
* disable_search: `false`
* disable_create_bulk: `true`
* disable_update_bulk: `true`
* disable_delete_bulk: `true`

It indicates corresponding action is disabled. Disabled action is not available in discovery and return HTTP status 404 when requested.

```js
  entity.disable_create_bulk = false;
```

## Collection Properties

Collection properties are simply properties related to data model.

### collection.name

It is a required property, defining name of the entity and also table/collection name in the storage.

```js
  entity.collection.name = "foo";
```

### collection.strict

**default:** `true`

By default, if an entity instance with an attribute not defined in attribute list cannot be created, or an attribute not defined in attribute list cannot be set by updating an instance. If `strict` property is set to `false` then attribute list is not checked. It is a safety measure, consider disabling `strict` carefully.

```js
  entity.collection.strict = false;
```

### collection.event_channels

Basyt uses [redis](http://redis.io) pubsub channels to publish Entity events. Whenever an entity instance is created, updated or deleted or an entity collection is dropped events published.

By default, event is published in channel `entity:{{entity name}}:{{object id}}`. If you want to receive event from extra channels, you may add channel names by defining this property. String or string array is accepted as value.

While defining event channel names you may use entity instance's attribute values in the name. A typical scenario is as follows;

  * You have a `car` entity, with _owner_id_ relation to `user` entity.
  * If you want to notify `user` on any update in its `car`s.
  * Then you need to add `"entity:car:{{obj.owner_id}}"` to event_channel property.
  * When your application is subscribed redis channel `"entity:car:123"` then it will receive events if user 123's cars are updated.

If entity instance does not have property given in channel name template, it will be replaced with empty string.

```js
  entity.collection.event_channels = ["entity:car:{{obj.owner_id}}", "entity:car:{{obj.service_id}}", "car:{{obj.id}}:alert"];
```

Received event may contain two properties; **action** and **entity_id**. **action** may have values `create` , `update`, `delete`, `drop`. If action is affecting a single entity instance, then **entity_id** contains id of afected instance.

### collection.methods

It defines an object with function properties, all of which will be methods of entity collection object. Following hook functions can be overriden by this property.

> Note 1: Be careful on signatures and return values of hook functions, it is a tedious quirk, you may spend long time tracking the errors.

> Note 2: You may override other functions of an entity collection, but it is also an error-prone and not-recommended implementation.

> Note 3: You may call methods defined in this property in other methods with **this** scope, remember, these methods are *methods of entity collection object*.

#### collection.methods.beforeCreate

```js
entity.collection.methods.beforeCreate = function (entity) {
      return [true, entity]; //HEADS UP! it is an array
  };
```

This method is called before an entity instance is created, i.e. entity collection's **create** method. `entity` argument contains validated data to be recorded to become entity instance. If id attribute is not explicitly given, it is undefined in that function.

#### collection.methods.afterCreate

```js
entity.collection.methods.afterCreate = function (model, entity) {
      return model;
  };
```

This method is called after an entity instance is created, after entity collection's **afterSave** method. `model` argument contains resulting entity instance, with id attribute. `entity` argument contains validated data to be recorded to become entity instance.

#### collection.methods.beforeUpdate

```js
entity.collection.methods.beforeUpdate = function (query, update, options) {
      return [false, update, query, options]; //HEADS UP! it is an array
  };
```
This method is called before an entity instance is updated, i.e. entity collection's **update** method. `query` argument contains validated query to be match instances to be updated. `update` argument contains validated update to be applied. `options` argument contains update options.

#### collection.methods.afterUpdate

```js
entity.collection.methods.afterUpdate = function (result, update, query, options) {
      return result;
  };
```
This method is called after an entity instance is updated, after entity collection's **afterSave** method. `result` argument contains resulting entity instance or instances, `query` argument contains validated query to be match instances to be updated. `update` argument contains validated update to be applied. `options` argument contains update options.

#### collection.methods.beforeSave

```js
entity.collection.methods.beforeSave = function (isNew, entityOrUpdate, query, options) {
      return isNew ? entityOrUpdate : [query, entityOrUpdate, options]; //HEADS UP! it is an array
  };
```
This method is called before an entity instance is saved, i.e. entity collection's **create** or **update** methods. `isNew` argument indicates if it is a new instance to be created, or update. If it is a new instance to be created, `entityOrUpdate` argument contains validated data to be recorded to become entity instance. If it is an update, `entityOrUpdate` argument contains validated update to be applied, `query` argument contains validated query to be match instances to be updated, `options` argument contains update options.

#### collection.methods.afterSave

```js
entity.collection.methods.afterSave = function (model, entityOrUpdate, query, options) {
      return [model, entityOrUpdate, query, options]; //HEADS UP! it is an array
  };
```
This method is called after an entity instance is saved, i.e. entity collection's **create** or **update** methods. `model` argument contains affected entity instance or instances. If it is a new instance to be created, `entityOrUpdate` argument contains validated data to be recorded to become entity instance. If it is an update, `entityOrUpdate` argument contains validated update to be applied, `query` argument contains validated query to be match instances to be updated, `options` argument contains update options.

#### collection.methods.beforeRead

```js
entity.collection.methods.beforeRead = function (query, options) {
      return [query, options]; //HEADS UP! it is an array
  };
```
This method is called before an entity instance is read, i.e. entity collection's **read** method. `query` argument contains validated query to be match instances to be read. `options` argument contains read options.

#### collection.methods.afterRead

```js
entity.collection.methods.afterRead = function (model, query, options) {
    return model;
  };
```
This method is called after an entity instance is read, i.e. entity collection's **read** method. `model` argument contains matched instance. `query` argument contains validated query to be match instances to be read. `options` argument contains read options.

#### collection.methods.beforeDelete

```js
entity.collection.methods.beforeDelete = function (query, options) {
      return [query, options]; //HEADS UP! it is an array
  };
```
This method is called before an entity instance is deleted, i.e. entity collection's **delete** method. `query` argument contains validated query to be match instances to be deleted. `options` argument contains delete options.

#### collection.methods.afterDelete

```js
entity.collection.methods.afterDelete = function (query, options) {
    return true;
  };
```
This method is called after an entity instance is deleted, i.e. entity collection's **delete** method. `query` argument contains validated query to be match instances to be deleted. `options` argument contains delete options.

#### collection.methods.beforeQuery

```js
entity.collection.methods.beforeQuery = function (query, options) {
      return [query, options]; //HEADS UP! it is an array
  };
```
This method is called before an entity collection is queried, i.e. entity collection's **query** or **count** methods. `query` argument contains validated query to be match instances. `options` argument contains query options.

#### collection.methods.afterQuery

```js
entity.collection.methods.afterQuery = function (list, query, options) {
    return list;
  };
```
This method is called after an entity collection is queried, i.e. entity collection's **query** or **count** methods. `list` argument contains matched instances. `query` argument contains validated query to be match instances. `options` argument contains query options.

### collection.attributes

It defines list of attributes that entity has. `attributes` property should be an Object. Each property of that object corresponds to an attribute of entity. These properties should have either a string value, indicating type of corresponding attribute or an object value defining properties of the corresponding attribute.

```js
entity.collection.attributes = {
		//example for string notation
		"field_one": "integer",
		//example for object notation
		"field_other": {
			type: "integer"
		}
}
```

## Collection's Attribute Properties

Properties can be grouped as structural, relation, indexing and validation properties.

### Structural Properties

#### type

**default:** `"string"`

It defines the type of the attribute. Available types are

* string
* integer
* decimal
* numeric, for strings containing only numbers. Different than integer since it may start with 0
* boolean
* email
* url
* datetime
* array
* object
* json, for strings that contain serialized JSON.
* relation

If attribute's type property is not defined, it is assumed to be string.

```js
entity.collection.attributes = {
		//example for type property
		"field": {
			type: "email"
		}
}
```

#### required

**default:** `false`

It indicates that attribute is required and entity instance cannot be created if it is undefined.

```js
entity.collection.attributes = {
		//example for required property
		"field": {
			type: "email",
			required: true
		}
}
```

#### readable

**default:** `true`

It indicates that attribute is included when entity instance is read and can be used in queries. If it is set to false, it will not be returned in read or query actions. Useful for special attributes to be protected, like tokens, passwords, keys. Note that if you define a attribute as NOT readable, you need to override default projection when you need to read this attribute using collection object.

```js
entity.collection.attributes = {
		//example for readable property
		"field": {
			type: "sting",
			readable: false
		}
}
```

#### writeable

**default:** `true`

It indicates that attribute's value can be updated by create and update methods. If it is set to false, attribute value cannot be updated after entity instance is created.

```js
entity.collection.attributes = {
		//example for writable property
		"field": {
			type: "sting",
			writeable: false
		}
}
```

#### default

It defines the default value to be set to attribute on entity instance's creation. It may be a value or a function to be evaluated.

> Note: `basyt-mongodb-collection` does not check if default value is valid or not. Also it does not control value after creation.

```js
entity.collection.attributes = {
		//example for default property
		"field": {
			type: "sting",
			'default': function(){ return new Date(); }
		}
}
```

#### fields

> Note: Useful only for **object** type attributes

It defines the property names allowed when object type attribute is set. If entity is not **strict** then it does not function.

For the following implementation, _button_ attribute of the entity cannot have a property with name other than _foo_ and _bar_.

```js
entity.collection.attributes = {
		//example for fields property
		"button": {
			type: "object",
			fields: ["foo", "bar"]
		}
}
```

#### element

> Note: Useful only for **array** type attributes

It defines the type and validation for elements of array type attribute's value.

For the following implementation, _stars_ attribute of the entity instance can only have strings as elements. _distances_ attribute of entity instance can only have decimal values between 1.5 and 15.5.

```js
entity.collection.attributes = {
		//example for element property
		"stars": {
			type: "array",
			element: "string"
		},
		"distances": {
			type: "array",
			element: {
				type: "decimal",
				min: 1.5,
				max: 15.5
			}
		}
}
```

### Relation Properties

#### entity

> Note: Useful only for relation attributes

It defines the entity to which attribute will establish relation. It implicitly makes type of attribute to **relation**. So once it is defined, defining type attribute is not necessary. On the other hand, to set up a many-to-one relation attribute type should be set to **array** explicitly.

```js
entity.collection.attributes = {
		//example for entity property
		//one-to-one relation
		"link_id": {
			type: "relation",
			entity: "link"
		},
		//one-to-many relation
		"group_ids": {
			type: "array",
			entity: "group"
		},
		//many-to-one relation
		"member_ids": {
			type: "relation",
			entity: "user",
			owner: "user",
			role: "members",
			foreign: "team_id"
		}
}
```

#### role

**default:** `"{{entity}}_collection"`

> Note: Useful only for relation attributes

It defines the name of the attribute which will contain the entities when entity instance is **deep** read.

For the following implementation, _stars_ attribute of the entity will have list of stars whose id's are recorded in star_ids attribute. Since _lone\_star\_id_ does not have **role** field, it will be mapped to _star\_collection_ attribute.

> Note: `basyt-mongodb-collection` does not check if attribute name is occupied. If same name is defined as an attribute, it will be overwritten, if there are more then one relations for same collection without role property then last one will be available, previous ones will be overwritten.

```js
entity.collection.attributes = {
		//example for role property
		"star_ids": {
			type: "array",
			entity: "star",
			role: "stars"
		},
		"lone_star_id": {
			type: "relation",
			entity: "star"
		}
}
```

#### foreign

> Note: Useful only for relation attributes

It defines the attribute of paired entity on which relation will be established. By default it is the id attribute of entity.

For the following implementation, relation will be established

```js
entity.collection.attributes = {
		//example for foreign property
		"star_id": {
			type: "relation",
			entity: "star",
			foreign: "code"
		}
}
```

#### owner

> Note: Useful only for relation attributes

It defines the entity that owns the relation information.

For the following implementation, it is the user entity instances that has an attribute _team\_id_ and actually owns the relation. When _team_ instance is **deep** read, then all users having same _team\_id_ with _team_ instance's _id_ will be available in attribute _members_.

```js
entity.collection.name = "team";
entity.collection.attributes = {
		//example for owner property
		"member_ids": {
			type: "relation",
			entity: "user",
			owner: "user",
			role: "members",
			foreign: "team_id"
		}
}
```

#### visible

**default:** true

> Note: Useful only for relation attributes

It indicates that relation will be read and set as attribute when entity instance is **deep** read.

```js
entity.collection.attributes = {
		//example for visible property
		"star_id": {
			type: "relation",
			entity: "star",
			visible: false
		}
}
```

#### transfer

**default:** `{}`

> Note: Useful only for one-to-one relation attributes

It defines the attribute values of the related entity that will be transferred to entity instance on creation.
Attribute accepts an object whose keys are related entity's attribute names and values are origin entity's attribute names.

For the following implementation, when _target_ instance is created, related _planet_ instance's _name_ and _distance_ attribute values will be transferred to _target_ instance's _planet_name_ and _distance_ attributes.

> Note 1: Destination attributes should be available in attribute list if entity is *strict*.

> Note 2: `basyt-mongodb-collection` does not check if attribute name is occupied. If same name is defined as an attribute, it will be overwritten, if there are more then one transfers with the same attribute name then last one will be saved, previous ones will be overwritten.

> Note 3: `basyt-mongodb-collection` does not update the transferred attributes when source value is changed.

```js
entity.collection.name = "target";
entity.collection.attributes = {
		//example for transfer property
		"planet_id": {
			required: true,
			type: "relation",
			entity: "planet",
			transfer: {
				name: "planet_name",
				distance: "distance"
			}
		},
		"planet_name": "string",
		"distance": "decimal"
}
```

### Indexing Properties

#### index

**default:** `false`

> Note: It may not be supported by all data storage types

It indicated that attribute will be indexed.

> Note: For `basyt-mongodb-collection` possible values are
* If it is set to `false` then attribute is not indexed
* If it is set to `-1` then attribute is indexed and sorted descending
* If it is set to any value logically `true` and not `-1`, attribute is indexed and sorted default.

```js
entity.collection.attributes = {
		//example for index property
		"field": {
			type: "string",
			index: true
		}
}
```

#### indexProps

> Note 1: Useful only for index attributes

> Note 2: It may not be supported by all data storage types

It defines data storage type specific index properties object to be evaluated by collection.

```js
entity.collection.attributes = {
		//example for indexProps property
		"field": {
			type: "string",
			index: true,
			indexProps: {
				expireAfterSeconds: 1440
			}
		}
}
```

#### primary

**default:** `false`

> Note 1: Useful only for index attributes

> Note 2: It may not be supported by all data storage types

It indicates that attribute will be used as id attribute on queries.

In MongoDB, automatic id attribute is named `_id` and even it is visible as string it is an BSON object. This needs a special treatment while doing queries. Considering that may be a common case to be handled for different data storage types, Basyt provides a mechanism to handle id attributes. `basyt-base-collection` injects a _validator_ for create, update and query operations that makes necessary transformation for id attribute.

> Note: Basyt does not check this attribute's value for uniqueness, it is optional role for data storage collection and not implemented in `basyt-mongodb-collection`

```js
entity.collection.attributes = {
		//example for primary property
		"field": {
			type: "string",
			index: true,
			primary: true
		}
}
```

#### idFunction

> Note 1: Useful only for primary attributes

It defines the function that transforms provided id value before used in data access actions.

```js
entity.collection.attributes = {
		//example for primary property
		"key": {
			type: "string",
			index: true,
			primary: true,
			idFunction: function(id) {
				return "some_prefix_" + id;
			}
		}
}
```

#### search

**default:** false

> Note: It may not be supported by all data storage types

It indicates that attribute will be indexed for text based search.

> Note: For `basyt-mongodb-collection` possible values are
* If it is set to `false` then attribute is not indexed for text based search
* If it is set to a **number** then attribute is indexed for text based search and its search weight is set to value
* If it is set to any value logically `true` and not a number, attribute is indexed for text based search and its search weight is set to 1.

```js
entity.collection.attributes = {
		//example for primary property
		"name": {
			type: "string",
			search: true
		}
}
```

### Validation Properties

#### maxLength

It defines maximum character length of the value that is valid.

#### minLength

It defines minimum character length of the value that is valid.

#### contains

It defines a string that value should contain to be valid.

#### notContains

It defines a string that value should NOT contain to be valid.

#### in

It defines an array of values that are valid.

#### notIn

It defines an array of values that are not valid.

#### max

It defines maximum numerical value that is valid.

#### min

It defines minimum numerical value that is valid.

#### regex

It defines a regular expression that value should match to be valid.

#### notRegex

It defines a regular expression that value should NOT match to be valid.

#### after

It defines the latest date for a datetime type attribute to be valid.

#### before

It defines the earliest date for a datetime type attribute to be valid.

#### notNull

It indicates attribute is not valid if its value is null.
