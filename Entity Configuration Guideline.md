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

## Collection Properties

Collection properties are simply properties related to data model.

### collection.storage

**default:** `"mongodb"`

It defines the data storage type. Currently only **mongodb** is available. For any data storage type, its module is required to be installed for application.

```js
  entity.collection.storage = "mongodb";
```

### collection.name

It is a required field, defining name of the table/collection name in the storage. Basyt does not control or prohibit two entities to use same table, but it is not throughly tested.

```js
  entity.collection.name = "foo";
```

### collection.strict

**default:** `true`

By default, if an entity instance with a field not defined in attribute list cannot be created, or a field not defined in attribute list cannot be set by updating an instance. If `strict` property is set to `false` then attribute list is not checked. It is a safety measure, consider disabling `strict` carefully.

```js
  entity.collection.strict = false;
```

### collection.event_channels

Basyt uses [redis](http://redis.io) pubsub channels to publish Entity events. Whenever an entity instance is created, updated or deleted or an entity collection is dropped events published.

By default, event is published in channel `entity:{{entity name}}:{{object id}}`. If you want to receive event from extra channels, you may add channel names by defining this property. String or string array is accepted as value.

While defining event channel names you may use entity instance's attribute values in the name. A typical scenario is as follows;

  * You have a `car` entity, with **owner_id** relation to `user` entity.
  * If you want to notify `user` on any update in its `car`s.
  * Then you need to add `"entity:car:{{obj.owner_id}}"` to event_channel property.
  * When your application is subscribed redis channel `"entity:car:123"` then it will receive events if user 123's cars are updated.

If entity instance does not have property given in channel name template, it will be replaced with empty string.

```js
  entity.collection.event_channels = ["entity:car:{{obj.owner_id}}", "entity:car:{{obj.service_id}}", "car:{{obj.id}}:alert"];
```

Received event may contain two fields; **action** and **entity_id**. **action** may have values `create` , `update`, `delete`, `drop`. If action is affecting a single entity instance, then **entity_id** contains id of afected instance.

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

This method is called before an entity instance is created, i.e. entity collection's **create** method. `entity` argument contains validated data to be recorded to become entity instance. If id field is not explicitly given, it is undefined in that function.

#### collection.methods.afterCreate

```js
entity.collection.methods.afterCreate = function (model, entity) {
      return model;
  };
```

This method is called after an entity instance is created, after entity collection's **afterSave** method. `model` argument contains resulting entity instance, with id field. `entity` argument contains validated data to be recorded to become entity instance.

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

It defines list of attributes that entity has. Object with keys as attribute names and values as attribute properties is accepted as property value.

## Collection's Attribute Properties
