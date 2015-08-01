## Introduction

When Yonca Teknoloji chose NodeJS as a preferred application development environment, we have observed that  [expressjs](http://expressjs.com/) is an excellent application framework, it provides a solid architecture and seamless flexibility, while it is preserving NodeJS's minimalist approach. Since we prefer rendering in client side, using AngularJS, we have concluded we do not expect any additional features from web framework.

However while we were developing our NodeJS applications, we observed that we repeat disturbingly frequent. We reviewed our repetitive declarations and implementations and looked for ways to reduce them, that is how Basyt is born. As a definition;

 > **Basyt** is a NodeJS module designed to reduce repetitive implementation while developing [expressjs](http://expressjs.com/) based NodeJS JSON API server applications.


## Requirements and Installation

Basyt requires NodeJS Redis, MongoDB installed. Once you have these, install Basyt modules for your application using npm:

```bash
$ npm install basyt
$ npm install basyt-mongodb-collection
```

## Design

As stated above, Basyt is roughly an extension over [expressjs](http://expressjs.com/). Basyt features are commonly implemented as middlewares. Basyt features are explained briefly in following paragraphs.

### Authentication
Basyt provides a user management mechanism based on [JSON Web Token](https://github.com/auth0/node-jsonwebtoken). That is mainly because Basyt is designed for API server applications and JWT authentication is more suitable for this subject.

Basyt builtin user entity has roles attribute and Basyt provides role based authorization middleware methods using that attribute. Builtin user entity's password field is salted and hashed using [bcrypt](https://github.com/ncb000gt/node.bcrypt.js) module.

Role based authorization middlewares are available only for HTTP requests. For the websocket connections [socketio-jwt](https://github.com/auth0/socketio-jwt) is used for authentication. Role based authorization for websocket connections is partially handled on event generation but it is socket handlers responsibility to check authorization so not completely implemented on Basyt.

In the client side, basyt-angular has `AuthInterceptor` service that intercepts all HTTP requests and injects required token seamlessly. As well websocket authorization is handled by basyt-angular's `Socket` service.

For anyone dive into details of JWT, this page is a good start:

  * [Json Web Tokens: Introduction](http://angular-tips.com/blog/2014/05/json-web-tokens-introduction/)

Following resources from Auth0 are also recommended:

  * [Using JSON Web Tokens as API Keys](https://auth0.com/blog/2014/12/02/using-json-web-tokens-as-api-keys/)
  * [Cookies vs Tokens. Getting auth right with Angular.JS](https://auth0.com/blog/2014/01/07/angularjs-authentication-with-cookies-vs-token/)

### Controllers

At the startup, Basyt application explores `controllers` folder and initializes **controllers**. In terms of Basyt,

> An **action** is an API function that is mapped to a URL endpoint

and

> A **controller** is a collection of logically related actions.

Each file in `controllers` folder is retrieved as a controller module that exports an object containing action declarations. Each actions url path, authorization level, HTTP method, etc. are declared individually.

Refer [Controller Configuration Guideline](Controller-Configuration-Guideline) for implementing controllers.


### Entities and Data Storage

At the startup, Basyt application explores `entities` folder and initializes **entities**, In terms of Basyt,

> An **entity** is a special controller with create, read, update, delete, list, query, count and other custom actions bound to a data set.

Each file in `entities` folder is retireved as an entity module that exports an object containing entity configuration. With respect to entity configurations Basyt creates **entities**; controllers bound to data storage methods. For each data storage type, Basyt needs collection modules inherited from [basyt-base-collection](https://github.com/ytlabs/basyt-base-collection). Currently only [MongoDB](http://www.mongodb.org) collection is available and it is the default storage type. Hence, if a Basyt application facilitates entities it should require [basyt-mongodb-collection](https://github.com/ytlabs/basyt-mongodb-collection).

Any entity action can be disabled, its authorization level can be set. Interceptors (functions to be invoked before any action or all actions), hook methods (functions to be called before or after data access methods) can be defined in entity files.

Refer [Entity Configuration Guideline](Entity-Configuration-Guideline) for implementing controllers.

Refer [Request Properties and Entity Actions](Request-Properties-and-Entity-Actions) for Entity Actions.

### Relation between Entities

One-to-one, one-to-many, many-to-one relations can be defined between entities using relation attributes. Read action can be set to retrieve related entity records on desired relation depth. It is implemented on collection module level and can have different behaviors for different data storage types.

### Data and Query Validation

Entity configuration includes declaration of entity's attributes. Based on attibute declaration, Basyt generates data and query validators for each entity. Data validated in create and update actions, queries are validated in read, update, delete, list, query and count actions.

### Entity Events

Basyt uses [redis](http://redis.io) pubsub channels to publish Entity events. Data storage methods emit entity events. It is intended to be consumed by web socket handlers, to notify client side on any data update. However it can be consumed by any other application that is capable to connect redis server.

## Why do we call it Basyt

In Turkish basit means _simple_. That is the motivation: an extension over expressjs to make things simpler. Since our company's initials are YT, we decided to call the project _basyt_, simple web package from Yonca Teknoloji.
