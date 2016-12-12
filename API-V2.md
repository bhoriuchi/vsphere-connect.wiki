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
v.type('VirtualMachine').get('vm-101').pluck('name').run().then((result) => {
  console.log(result.name)
})
```
---

### `v.client` ( [`callback`] ) &#8680; { `Promise` }

Gives user access to the backend client the command/query builder uses. Returns a `Promise` that Resolves to the client instance

**Parameters**

* [`callback`] { `Function` } - Error first callback with signature `callback`(`error`, `client`)

---

### `get` ( `id` ) &#8680; { `v` }

Gets a single Entity. The type method should be chained before this method

**Parameters**

* `id` { `String` } - The ManagedEntity ID (e.g. `vm-102`)
