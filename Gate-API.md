### What's a gate & policy?
Gates are closure that returns a boolean to determine if the user is allowed to perform an action.<br>
Policies are classes that let you organise your authorisation around a particular model or resource.

Those are defined using the `Gate` facade. You need to required it via `node-fence`.

```javascript
const Gate = require('node-fence').Gate
```

### Writing Gates

To define a new gate you will need to call the `define` method on the `Gate` facade.

```javascript
Gate.define('nameOfTheGate', (user, resource) => {
  // Write your payload here.
  // You should return a boolean value
  // example: return user.id === resource.author_id
})
```

The parameter of the callback will be send via the [Guard](https://github.com/Slynova-Org/node-fence/wiki/Guard-API) facade.

### Writing Policies

**Gate.policy()**

To define a new policy you will need to call the `policy` method on the `Gate` facade.

```javascript
// post is an ES2015 Object
Gate.policy(post, PostPolicy)
```

The first argument is the object you want to define the policy for. It can be a [simple JSON](https://github.com/Slynova-Org/node-fence/blob/master/tests/stubs/post.json) or an [ES2015 class](https://github.com/Slynova-Org/node-fence/blob/master/tests/stubs/Post.js).

The policy is an [ES2015 class](https://github.com/Slynova-Org/node-fence/blob/master/tests/stubs/PostPolicy.js).