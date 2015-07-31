To simplify things in web pages connecting Basyt applications, we provide `basyt-angular` AngularJS module.

## Auth Service

### Methods

#### Auth.getUser ()

Returns locally stored user entity data.

#### Auth.login (credentials, rememberMe)

Performs `user:login` request, evaluates the response. `credentials` argument should have two properties: **email** and **password**.
Before performing login request, method functionally logout by erasing stored user entity data and user token.
Upon successful login, **user:login** event is broadcasted from _$rootScope_.
User entity data is stored with `auth_user` key in local storage.
User token is stored with `auth_token` key in local storage.
$rootScope.activeUser is set to user entity data received.
If user has 'LORD' role, $rootScope.activeUser.user_state is set to 'LORD'.
If user has 'ADMIN' role but not 'LORD' role, $rootScope.activeUser.user_state is set to 'ADMIN'.
If user has not 'ADMIN' or 'LORD' role, $rootScope.activeUser.user_state is set to 'USER'.

#### Auth.logout ()

Erases stored user data and user token, then makes _$rootScope_ broadcast **user:logout** event. $rootScope.activeUser is set to Anonymous user.

#### Auth.register (formData)

Performs `user:register` request, evaluates the response. `formData` argument should have all required fields of user entity.
Before performing register request, method functionally logout by erasing stored user entity data and user token.
Upon registery, same procedure is performed with successful login.

#### Auth.authenticate ()

Performs `user:authenticate` request, evaluates the response. If response is not successful, then calls performs logout by calling Auth.logout method.

#### Auth.isAuthenticated (level, check_remote)

Checks if user is authenticated. Checks also authorization level, if it is not `"USER"`.
If `check_remote` is not true, It checks if locally stored user entity data confirms the authorization level.
If `check_remote` is true, It connects to basyt server and gets confirmation from remote server.

Since essentially user cannot access unauthorized data on the server side, it is not a big concern if locally stored user data is forged. So for most of the time, you will not need `check_remote` to be true.

#### Auth.isAdmin ()

Checks if user has `ADMIN` role.

#### Auth.isLord ()

Checks if user has `LORD` role.

#### Auth.authorize (level)

Checks if user has authorization level passed by `level` argument.
