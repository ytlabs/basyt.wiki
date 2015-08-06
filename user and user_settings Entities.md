Basyt provides builtin user management. To enable it, In the configuration `enable_auth` property should be `true`. Note that application requires `basyt-mongodb-collection` to for user management.

Once user management is enabled, Basyt introduces two entities: **user** and **user_settings**. **user** is the entity for user credentials. Authentication and authorization of users are handled using this entity.
**user_settings** is a modified to be a storage for user settings. It is created once user instance is created and destroyed if related user instance is destroyed. Setting updates are done by custom actions.

## user Entity Attributes
user entity has following attributes;

### name

* **type:** `"string"`
* **required:** `true`
* **search:** `true`

### email

* **type:** `"email"`
* **required:** `true`
* **search:** `true`
* **index:** `true`
* **index properties:** `{unique: true}`

### password

* **type:** `"string"`
* **minimum length:** `6`
* **required:** `true`
* **readable:** `false`

### roles

* **type:** `"array"`
* **default:** `["USER"]`
* **in:** `["USER", "ADMIN", "LORD"]`

### created_at

* **type:** `"datetime"`
* **default:** `new Date()`
* **readable:** `false`
* **writeable:** `false`

### Customizing user Entity Attributes

User entity attributes can be customized by Basyt Configuration. `basyt.auth.userExtraFields` property extends user entity attributes for customization.

In the following example, `userExtraFields` adds a new attribute `group_ids` and modifies `roles` attribute.

```js
GLOBAL.APP_CONFIG.basyt.auth.userExtraFields = {
  group_ids : {
    type: 'array',
    entity: 'group',
    role: 'groups'
  },
  role: {
    type: 'array',
    element: {
        type: "string",
        in: ["USER", "ADMIN", "LORD"]
    }
  }
};
```

## user Entity Actions

Refer [Request Properties and Entity Actions](Request-Properties-and-Entity-Actions) for detail.

create_bulk, update_bulk and delete_bulk actions are disabled for user entity. Authorization levels for user actions are given below

* **create:** `"ADMIN"`
* **read:** `"USER"`
* **update:** `"USER"`
* **delete:** `"ADMIN"`
* **list:** `"ADMIN"`
* **query:** `"ADMIN"`
* **count:** `"ADMIN"`
* **search:** `"ADMIN"`

user entity action authorization levels can be customized by Basyt Configuration `basyt.auth.userAPIAuthLevels` property.

```js
GLOBAL.APP_CONFIG.basyt.auth.userAPIAuthLevels = {
  list: "USER",
  query: "USER",
  count: "USER"
};
```

---

There is **restrict authorization** interceptor defined for `read` and `update` user entity. It restricts users without **AUTH** and **LORD** role to read or update only its own user entity instance. These interceptors can be disabled by `basyt.auth.userDisableAuthRestriction`. Additional interceptors can be introduced by Basyt Configuration `basyt.auth.userAPIInterceptors` property.

```js
GLOBAL.APP_CONFIG.basyt.auth.userAPIInterceptors = {
  list: [functionA],
  read: [functionB],
  update: FunctionC
};
```

Defined interceptors for `read` and `update` are called after **restrict authorization** interceptor if it is not disabled.

---

user entity has two custom actions;

### login

* **path:** `/login`
* **method:** `post`

Action for users to login. It requires two properties in request.body: **email** and **password**. On successful login, response contains `result` property containing user that is logged in.

### authenticate

* **path:** `/a`
* **method:** `get`

Action for users to verify authentication.

> Note: TODO passwordResetRequest, passwordReset and passwordChange custom actions will be implemented.

Additional custom actions can be introduced by Basyt Configuration `basyt.auth.userCustomActions` property.

## user Entity Events

Custom event channels for user entity can be defined by Basyt Configuration `basyt.auth.userEventChannels` property.

```js
GLOBAL.APP_CONFIG.basyt.auth.userEventChannels = ["group:{{obj.group_id}}:user_update"];
```

## customizing JWT token fields

Finally, attributes to be included in JWT token can be customized by Basyt Configuration `basyt.auth.userTokenFields` property.

By default, `name`, `email`, `roles` attributes are selected.

```js
GLOBAL.APP_CONFIG.basyt.auth.userTokenFields = ["organization_id"];
```

## user_settings Entity

It is a special entity, all of its native actions (create, read, delete etc.) are disabled.
`user_settings` entity cannot be queried, listed or searched.
Only user is authorized to access its custom actions.

Every setting key is kept as an attribute in `user_settings` storage internally.

Following custom actions are available for `user_settings`;

### get

* **path:** `/`
* **method:** `get`

Action for reading user settings.

### set

* **path:** `/set/:field`
* **method:** `put`

Action for setting requested `field` of settings to `request.body.value`.

### unset

* **path:** `/unset/:field`
* **method:** `delete`

Action for unsetting/deleting requested `field` from settings.

### push

* **path:** `/push/:field`
* **method:** `put`

Action for pushing `request.body.value` to requested list named `field` of settings.

### pull

* **path:** `/pull/:field`
* **method:** `put`

Action for removing `request.body.value` from requested list named `field` of settings.
