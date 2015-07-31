In terms of Basyt, a **controller** is a collection of logically related actions.

Controllers are generated with respect to configuration files. Controller configuration files should export an Object action configurations as properties.

> Warning: The object should not have any property that is not an action configuration.

 The minimal template for a controller configuration with a single action is as follows:

 ```js
 module.exports = {
    action: {
        path: '/action',
        method: 'get',
        auth_level: 'ANON',
        action: function (req, res) {
            return res.json({success: true});
        }
    }
};
 ```

## Action Configuration Properties

### path

It defines the endpoint URL path that action will be available. Complete URL path consists of following sections

1. entity path, defined in basyt configuration, `/` by default
2. controller or entity name, for controllers configuration filename, for entities defined in entity configuration
3. action path, defined in action configuration

### method

It defines HTTP method for requesting the action.

### auth_level

**default:** 'ANON'

>  Note: Useful if builtin user management is enabled.  

It defines the authorization level to be required to access the action.

### interceptors

It defines the interceptors to be invoked before the action. It can be either a single function or an array of functions. These functions are exactly expressjs' middleware functions with following signature

```js
var interceptor = function(req, res, next) {
  //req contains expressjs' request object
  //res contains expressjs' response object
  //next is the function to be called
  //to pass to interceptor function
  next();
}
```

> Caution: forgetting to call next function may cost long time, request fails to be responded when you did not return response and did not call next function. Be careful about it.

Refer [Basyt Request Properties and Entity Actions](Request-Properties-and-Entity-Actions) for further information on implementing interceptors and actions.

### action

It defines the function that produces the response.

```js
var action = function(req, res, next) {
  //req contains expressjs' request object
  //res contains expressjs' response object
  //response should be returned at the end.
  return res.json({success: true});
}
```
Refer [Basyt Request Properties and Entity Actions](Request-Properties-and-Entity-Actions) for further information on implementing interceptors and actions.
