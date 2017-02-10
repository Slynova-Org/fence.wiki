`Gate` will let you define a _gate_ and a _policy_. Both of these terms are simple function that should return a boolean to know if the user is authorised to do an action.

Let's begin by getting the `Gate` facade from `node-fence`.

```javascript
const Gate = require('node-fence').Gate
```

--

**Gate.define()**
To define a new gate you will need to call the `define` method.

```javascript
Gate.define('nameOfTheGate', (user, resource) => {
  // Write your payload here.
  // You should return a boolean value
  // example: return user.id === resource.author_id
})
```

The parameter of the callback will be send via [Guard](https://github.com/Slynova-Org/node-fence/wiki/Guard-API).

-- 

**Gate.policy()**

You can also define a _policy_ by using the `policy` method.

```javascript
Gate.policy(post, PostPolicy)
```

You have more information about [Policy]() in the wiki page.