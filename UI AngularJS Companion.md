To simplify things in web pages connecting Basyt applications, we provide `basyt-angular` AngularJS module.

`basyt-angular` depends on [ui-router](https://github.com/angular-ui/ui-router). If an `$alert` service is available (like [angular-strap](https://github.com/mgcrea/angular-strap)) then it utilizes it for alerts.

## Installation

`basyt-angular` is available in Bower

```
bower install basyt-angular
```

## Services

### BasytAuth Service

Service for controlling Basyt Authentication state.

#### BasytAuth.getUser()

Returns locally stored user entity data.

#### BasytAuth.login(credentials, rememberMe)

Performs `user:login` request, evaluates the response. `credentials` argument should have two properties: **email** and **password**.
Before performing login request, method functionally logout by erasing stored user entity data and user token.
Upon successful login, **user:login** event is broadcasted from _$rootScope_.
User entity data is stored with `auth_user` key in local storage.
User token is stored with `auth_token` key in local storage.
$rootScope.activeUser is set to user entity data received.
If user has 'LORD' role, $rootScope.activeUser.user_state is set to 'LORD'.
If user has 'ADMIN' role but not 'LORD' role, $rootScope.activeUser.user_state is set to 'ADMIN'.
If user has not 'ADMIN' or 'LORD' role, $rootScope.activeUser.user_state is set to 'USER'.

#### BasytAuth.logout()

Erases stored user data and user token, then makes _$rootScope_ broadcast **user:logout** event. $rootScope.activeUser is set to Anonymous user.

#### BasytAuth.register(formData)

Performs `user:register` request, evaluates the response. `formData` argument should have all required fields of user entity.
Before performing register request, method functionally logout by erasing stored user entity data and user token.
Upon registery, same procedure is performed with successful login.

#### BasytAuth.authenticate()

Performs `user:authenticate` request, evaluates the response. If response is not successful, then calls performs logout by calling Auth.logout method.

#### BasytAuth.isAuthenticated(level, check_remote)

Checks if user is authenticated. Checks also authorization level, if it is not `"USER"`.
If `check_remote` is not true, It checks if locally stored user entity data confirms the authorization level.
If `check_remote` is true, It connects to basyt server and gets confirmation from remote server.

Since essentially user cannot access unauthorized data on the server side, it is not a big concern if locally stored user data is forged. So for most of the time, you will not need `check_remote` to be true.

#### BasytAuth.isAdmin()

Checks if user has `ADMIN` role.

#### BasytAuth.isLord()

Checks if user has `LORD` role.

### BasytAuthInterceptor Service

Service for intercepting HTTP requests to add authentication token. `basyt-angular` module pushes this iterceptor to *$httpProvider.interceptors*

#### BasytAuthInterceptor.request(config)

Request interceptor adds authentication token to HTTP Header.

#### BasytAuthInterceptor.responseError(response)

If response status is 401 or 403 erases authentication data from local storage and makes _$rootScope_ broadcast **user:anonymous** event.

### BasytRequest Service

Service to conduct all requests directed to Basyt application. On launch, it retrieves discovery data from Basyt application. It enables developper to call any Basyt application API endpoint without knowing its physical URL path or method. It encapsulates **$http** service.

#### BasytRequest(endpoint, parameters)

`endpoint` argument contains API endpoint name to be requested.
Endpoint name consists of two parts, controller name and action name concatenated by colon.
Hence for entity **car**, action **read** has endpoint name **car:read**.

`parameters` argument is passed to $http service as `config` parameter.
Of course even `url` property of `parameters` exists, it is overwritten with endpoint's URL.

There is a special property of `parameters`: **urlParams**. It is used to generate URL with parameters.
For instance, **car:read** endpoint's url is `/car/:entity_id`. To read **car** with **entity_id** `800` url should be `/car/800`. Hence service should be called as `BasytRequest("car:read", {urlParams: {entity_id: 800}})`

### BasytSocket Service

Service to estabish connection with Basyt application websocket server. It requires `socket-io`.

#### BasytSocket.connect()

Connects to Basyt application websocket server and sends authentication token. It is automatically called on launch.

#### BasytSocket.subscribe(channel, data)

Emits `subscribe` event through websocket connection with payload `{resource: channel, data: data}`.

#### BasytSocket.unsubscribe(channel, data)

Emits `unsubscribe` event through websocket connection with payload `{resource: channel, data: data}`.

#### BasytSocket.on(event, cb)

Adds listener for `event` to call `cb` when `event` is received through websocket.

#### BasytSocket.off(event, cb)

Removes listener for `event` to call `cb`.

### BasytEntityBridge Service

It retrieves all of entity instances from server and maintain the list up-to-date using BasytSocket events.

> Note: Service is good for entities with small number of instances.

This service should be instantiated in seperate services for each entity. Assume there are `brand` and `manufacturer` entities to be bridged. Then There should be two seperate services for each.

```js
angular.module('myApp')
  .service('BrandBridge', function(BasytEntityBridge) {
    return new BasytEntityBridge('brand');
  })
  .service('ManufacturerBridge', function(BasytEntityBridge) {
    return new BasytEntityBridge('manufacturer');
  })
```

#### BasytEntityBridge(entity, map)

`entity` argument defines the name of the entity, `map` is an optional function that modifies every instance before serving them.

#### BasytEntityBridge.bind()

Method returns an accessor object with following functions

##### accessor.list

It is the data member that contains the list of entities.

##### accessor.item(id)

Returns the instance with given `id`

##### accessor.listen(notifyCallback)

Registers `notifyCallback` function to be called when entity is updated.

##### accessor.unbind()

Unregisters all callback functions registered by accessor object.

Here is an example of using an Entity Bridge

```js
  var accessor = BrandBridge();
  $scope.brandList = accessor.list;  

  accessor.listen(function(){
    $scope.brandList = accessor.list;
    $scope.favoriteBrand = accessor.item(12);
  });

  $scope.$on('$destroy', function(){
    accessor.unbind();
  })
```

### BasytLocalStorage

Wrapper service for using browser's local storage.

#### BasytLocalStorage.get(key)

Returns the item on the local storage with accessed by `key`.

#### BasytLocalStorage.set(key, val)

Stores the item `val` to the local storage with `key`.

#### BasytLocalStorage.unset(key)

Removes the item on the local storage with accessed by `key`.

## Values

### BasytServer

Has three properties

* **host:** Defines Basyt application base url.
* **socket:** Defines Basyt application websocket base url.
* **socketOptions:** Defines websocket connection options.

### BasytAnonState

Defines ui-route state name that user is redirected when tried to access authorized page anonymously.

### BasytAuthMessages

Text messages to be shown if $alert service is available. Following messages are available

* **loginRequired:** Shown when user tried to access authorized page anonymously.
* **loginSuccess:** Shown when user logins successfully.
* **loginFailed:** Shown when user could not login.
* **logoutSuccess:** Shown when user logouts successfully.
* **authFailed:** Shown when authorization is failed.
