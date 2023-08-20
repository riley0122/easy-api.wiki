When writing your code make sure to export your function as shown:
```js
module.exports = {
    execute(res, req, headers){
        // Your code
    }
}
```

You can get some modules from the server aswell.
Namely 'error' and 'authProvider'.
You can import them as such:
```js
const { error, authprovider } = require('../server');
```

[Find out how to use them](https://github.com/lucasammer/easy-api/wiki/using-the-standard-'modules') 