# Basyt Configuration Guideline

Basyt application configuration relies on global variable APP_CONFIG. Recommended way to setup an application is to have a `config.js` file at application root folder which declares APP_CONFIG global, and also exports the configuration object as a module. The minimal template for config.js is as follows:

```js
GLOBAL.APP_CONFIG = {
    base_folder: __dirname + '/',
    basyt: {}
};

module.exports = GLOBAL.APP_CONFIG;
```

Of course this configuration simply configures nothing. `base_folder` and `basyt` properties are required. Assuming `config.js` is placed in application root folder, instead of hardcoding path, NodeJS variable `__dirname` is used to get base folder path. You may prefer to set hardcoded path, however keep in mind you need absolute path, and it may be extra work to preserve portability.

> Since this configuration object will be global, i.e. can be accessed from any module on runtime, it may be a suitable place to put your own global configuration properties as well. But keep your own configuration properties in other field, do not put them under `basyt` property.

## Core Configuration Properties

### basyt.port

**default:** `8080`

It defines the port number that Basyt application will listen.

```js
GLOBAL.APP_CONFIG.basyt.port = 8580; ///my favorite port
```


### basyt.entity_path

**default:** `"/"`

It defines url base path for API endpoints.

```js
GLOBAL.APP_CONFIG.basyt.entity_path = "foo";
```

For a basyt application hosted in host `hostname.com` in port `8580`, for an entity `miracle`, list action's url is;
* if `entity_path` is not set, `https://hostname:8580/miracle/list`
* if `entity_path` is set to `foo`, `https://hostname:8580/foo/miracle/list`

### basyt.controllers_folder

**default:** `APP_CONFIG.base_folder + "controllers"``

It defines path for folder that contains controller configurations. This path is explored and controller configurations are imported at application startup. Folder should not contain anything other than controller configurations.

```js
GLOBAL.APP_CONFIG.basyt.controllers_folder = "/preferred/place/for/controllers";
```

### basyt.entities_folder

**default:** `APP_CONFIG.base_folder + "entities"``

It defines path for folder that contains entity configurations. This path is explored and entity configurations are imported at application startup. Folder should not contain anything other than entity configurations.

```js
GLOBAL.APP_CONFIG.basyt.entities_folder = "/preferred/place/for/entities";
```

### basyt.enable_ws

**default:** `true`

It enables socket.io based websocket.

```js
GLOBAL.APP_CONFIG.basyt.enable_ws = false;
```

### basyt.enable_cors

**default:** `false`

It enables setting CORS headers. If your web application is hosted in some different domain or subdomain and you are accessing Basyt application, you need to setup CORS by setting `enable_cors` to `true` and defining `cors` property for parameters

```js
GLOBAL.APP_CONFIG.basyt.enable_cors = true;
//HEADS UP! It is not enough, you will need to set CORS parameters as well.
```

### basyt.cors

It has no default value. You need to define CORS parameters if you want to enable CORS. This property requires an object value with following fields.

#### basyt.cors.origin

It defines domain to be allowed. It may be either a domain or `*` to allow access from any origin. See [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS#Access-Control-Allow-Origin) for details.

#### basyt.cors.methods

It defines HTTP methods to be allowed. It is a string with comma seperated HTTP method names. See [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS#Access-Control-Allow-Methods) for details.

#### basyt.cors.headers

It defines HTTP header fields to be allowed. It is an array of header names to be allowed. `Content_Type` is already included. If Basyt Authentication is enabled, `Authorization` header is also included.

```js
//Once you enable CORS
GLOBAL.APP_CONFIG.basyt.enable_cors = true;

GLOBAL.APP_CONFIG.basyt.cors = {
  origin: 'http://some.other.com',
  methods: 'GET,PUT,POST,DELETE',
  headers: ['Fancy-Header-May-Happen']
};
```

### basyt.enable_auth

**default:** `false`

It enables Basyt's builtin User entity and authentication. You need to configure auth property when you enable builtin user entity.

> Note: Builtin user entity requires `basyt-mongodb-collection` and a mongodb setup.

```js
GLOBAL.APP_CONFIG.basyt.enable_auth = true;
//HEADS UP! It is not enough, you will need to set authentication parameters as well.
```

### basyt.auth

It has no default value. You need to define authentication parameters if you wan to enable builtin user entitiy. This property requires an object value with following fields.

#### basyt.auth.token

That is the string to be used to by jsonwebtoken to hash user data to generate token.

#### basyt.auth.method

Currenty only supported method is 'jwt'. It should be set explicitly.

```js
//Once you enable authentication
GLOBAL.APP_CONFIG.basyt.enable_auth = true;

GLOBAL.APP_CONFIG.basyt.auth = {
  token: 'your.secret.token',
  method: 'jwt'
};
```


### basyt.disable_discovery

**default:** `false`

When discovery is not disabled, GET request to Basyt application responds list of all available URL endpoints, version of the application an its uptime.

> Note: basyt-angular depends on discovery feature. So if you plan to utilize basyt-angular do not disable discovery

```js
GLOBAL.APP_CONFIG.basyt.disable_discovery = true;
```

## Additional Configuration Properties

These include configuration parameters for any additional application configurations. Currently only one for `basyt-mongodb-collection` is present. However once other auxillary modules appear, their configuration will be added acordingly.

### mongodb

It is the scope for `basyt-mongodb-collection`. Currently basyt-mongodb-collection uses [promised-mongo](git://github.com/gordonmleigh/promised-mongo.git) and this object is passed as argument to initialize promised-mongo's database instance.

```js
GLOBAL.APP_CONFIG.mongodb = "my_mongodb_database_name";
```

## Example config.js file

Wrapping up all parameters above, an example config.js file may be given as

```js
GLOBAL.APP_CONFIG = {
    base_folder: __dirname + '/',
    basyt: {
      port: 8080,
      controller_path: '/',
      entity_path: '/',
      enable_ws: true,
      enable_cors: true,
      cors: {
        origin: '*',
        methods: 'GET,PUT,POST,DELETE',
        headers: ['Fancy-Header-May-Happen']
      },
      enable_auth: true,
      auth: {
        method: 'jwt',
        token: 'very.secret.token'
      },
      disable_discovery: false
    },
    mongodb: 'basyt_app'
};

module.exports = GLOBAL.APP_CONFIG;
```
