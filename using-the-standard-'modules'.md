# using error
You can use error to send an error to the client.
'error' Has a minimum of 2 parameters and a maximum of 4

`error(code: int, res: Object, doshow: bool = showerrors, data: string = "nothing to show")` 

Where code is the HTTP code the server returns.

res is the res object (from express).

doshow is if it will show an error page (by default what is set in `config/server.json`).

data is any additional string you want to send to the user.

# using authprovider
You can use the authprovider to authenticate the user

## auth0
You can use the auth0 class in the authprovider to authenticate users with auth0.
This will allow all auth0 users to access your API.

An auth0 object can be constructed as shown:
```js
let auth = new authprovider.auth0(key: string);
```
Valid keys for auth0 are the user's user ID from auth0 encoded in base64_url.

You can validate keys by creating an auth0 object then calling the `isValid` function like this:
```js
auth.isValid((valid) => {
    // Your code
})
```

## defualt
The internal key system that easy-api uses is very simple.
all keys are stored in the keyfile with a value of `false`. If their value is `true` they will be considered a master and will have permissions.

You can check if a key is valid or the master with the authprovider as such:
```js
// Check if key is valid
authprovider.defaults.validKey(key: string);
// Check if key is master
authprovider.defaults.isMaster(key: string);
``` 

You cannot create/add users using the authprovider