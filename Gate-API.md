# Gate API

`Gate` will let you define a "gate" and a policy.

Let's begin by getting the `Gate` facade from `node-fence`.

```javascript
const Gate = require('node-fence').Gate
```

To define a new gate you will need to call the `define` method.

```javascript
Gate.define('nameOfTheGate', (user, resource) => {
  // Write your payload here.
  // You should return a boolean value
  // example: return user.id === resource.author_id
})
```

The parameter of the callback will be send via `Guard`.

You can also define a "policy" by using the `policy` method.


```javascript
Gate.policy(post, PostPolicy)
```

You have more information about [Policy] in the wiki page.