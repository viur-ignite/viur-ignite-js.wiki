# Cookie

Handle cookies very easy with the `cookie` namespace


## Index
- [cookie.writeCookie](#cookie.writeCookie) - create or update a cookie
- [cookie.getCookie](cookie.getCookie) - get the value of a cookie
- [cookie.deleteCookie](cookie.deleteCookie) - delete a cookie


## cookie.writeCookie

Create or update a cookie 

```js
cookie.writeCookie (name, value, expires, path, domain)
```

### Parameters
**name** (string)  
Representing the name of the cookie

**value** (string)  
Representing the value of the cookie

**expires** (string)  
Optional. Representing the expiration date in days of the cookie (e.g. 7 means in one week)

**path** (string)  
Optional. The path gives you the chance to specify a directory where the cookie is active 

**domain** (string)  
Optional. Tells the browser to which domain the cookie should be sent


## cookie.getCookie

get the value of a cookie

```js
cookie.getCookie (name)
```

### Parameters
**name** (string)  
Representing the name of the desired cookie


## cookie.deleteCookie

delete a cookie

```js
cookie.deleteCookie (name)
```

### Parameters
**name** (string)  
Representing the name of the to be deleted cookie