### `VSphereConnect` ( `host`, `options` ) &#8680; { `v` }

**Parameters**

* `host` { `String` } - hostname, FQDN, or ip address to a vCenter or ESX(i) host
* `options` { `Object` } - options hash
  * `username` { `String` } - vSphere user name, optional if token specified for authentication
  * `password` { `String` } - corresponding password to username, optional if token specified for authentication
  * `token` { `String` } - the id portion of a soap cookie. Can be obtained/set via the `v.token()` command after authentication with username/password. Does not work on ESX(i) hosts
  * [`ignoreSSL=false`] { `Boolean` } - ignore SSL errors/checks
  * [`login=true`] { `Boolean` } - automatically log in. When false a call to the `.login()` method must be made in order to log in
  * [`cacheKey`] { `String` | `Function` } - A `String` or `Function` who's return value will be used for indexing the `WSDL` cache. By default the key is created as `VMware-<apiType>-<apiVersion>` (ie `VMware-VirtualCenter-6.0`)
  * [`soapEvents`] { `Object` } - hash of SOAP event handlers
    * [`request`] { `Function` } - listens for SOAP `request` events
    * [`response`] { `Function` } - listens for SOAP `response` events
    * [`error`] { `Function` } - listens for SOAP `error` events
    * [`fault`] { `Function` } - listens for SOAP `fault` events

---

### `v`

The `v` instance is a chained command/query builder. A call to the `.run()` method executes the method chain and returns a `Promise` that resolves to the processed output

##### Example
```js
v.type('VirtualMachine')
  .get('vm-101')
  .pluck('name')
  .run()
  .then((result) => {
    console.log(result.name)
  })
```
---

### `v.client` ( [`callback`] ) &#8680; { `Promise` }

Gives user access to the backend client the command/query builder uses. Returns a `Promise` that Resolves to the client instance

**Parameters**

* [`callback`] { `Function` } - Error first callback with signature `callback`(`error`, `client`)

---

### `v.get` ( `id` ) &#8680; { `v` }

Gets a single Entity. The type method should be chained before this method

**Parameters**

* `id` { `String` } - The ManagedEntity ID (e.g. `vm-102`)

---

### `v.limit` ( `maxResults` ) &#8680; { `v` }

Sets a limit on the number of results to return

**Parameters**

* `maxResults` { `Int` } - Maximum number of results

---

### `v.logout` ( ) &#8680; { `Promise` }

Immediately logs the user out of vSphere

---

### `v.nth` ( `index` ) &#8680; { `v` }

Selects the nth result from a collection of results

**Parameters**

* `index` { `Int` } - The index to select

---

### `v.offset` ( `skip` ) &#8680; { `v` }

Returns results starting from a specific offset. *Note* since the vSphere method `RetrievePropertiesEx` does not have an offset method, all records are selected and then filtered

**Parameters**

* `skip` { `Int` } - Number of results to skip

---

### `v.run` ( [`callback`] ) &#8680; { `Promise` }

Runs the method chain and returns a `Promise` that resolves to the result. Optionally you can provide an error first callback as a parameter

**Parameters**

* [`callback`] { `Function` } - Error first callback with the signature `callback`(`error`, `result`)

---

### `v.session` ( ) &#8680; { `v` }

Gets the current session object

---

### `v.token` ( [`setToken`] ) &#8680; { `v` }

When called with no parameters, returns the current session token that can be used to authenticate. When called with a token, switches authentication to use that token

* [`setToken`] { `String` } - Token to set for authentication

---

### `v.type` ( `typeName` ) &#8680; { `v` }

Sets the type to query/run commands on. Also creates a new instance of `v`. Additionally several type name aliases have been created to speed development (e.g. `VirtualMachine` has the alias of `vm`)

* `typeName` { `String` } - Type name to set

---

### `client`

If you want to bypass using the `v` query/command builder and use the client directly as you would in the `v1` api you can call `v.client()` to access the client instance

---

### `client.destroy` ( `args`, [`options`], [`callback`] ) &#8680; { `Promise` }

Destroys a ManagedEntity

**Parameters**

* `args` { `Object` } - arguments object
  * `type` { `String` } - type name, optional if `moRef` specified
  * `id` { `String` } - id of the ManagedEntity to destroy, optional if `moRef` specified
  * `moRef` { `ManagedObjectReference` } - optional if `type` and `id` are specified
* [`options`] { `Object` } - options hash
  * [`async=true`] { `Boolean` } - when `false`, returns a task monitor that does not resolve until task completion
* [`callback`] { `Function` } - error first callback that returns the destroy task

---
