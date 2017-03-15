Let's require both Facade from `node-fence`.

```javascript
const Gate = require('node-fence').Gate
const Guard = require('node-fence').Guard
```

Then let's define some [gate](https://github.com/Slynova-Org/node-fence/wiki/Gate-API) using the `gate` method.

```javascript
Gate.define('posts.update', (user, post) => {
  return user.id === post.author_id
})

Gate.define('seeGreetings', user => {
  return user.id === 1
})
```

Now you are able to call Guard somewhere inside your code to check the authorization of a user.

```javascript
// We are defining the default User that Guard will use
// when he checks a gate/policy.
Guard.setDefaultUser({ id: 1 })

if (yield Guard.allows('seeGreetings')) {
  console.log('Hello World!')
}

// ...
```
