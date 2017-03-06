The package may seems complicated but it's very simple.

Let's require both Facade from the `node-fence`.

```javascript
const Gate = require('node-fence').Gate
const Guard = require('node-fence').Guard
```

Then let's define some _gate_.

```javascript
Gate.define('posts.update', (user, post) => {
  return user.id === post.author_id
})

Gate.define('seeGreetings', user => {
  return user.id === 1
})
```

Then, somewhere inside your code you need to call Guard to check the policy of a user.

```javascript
Guard.setDefaultUser({ id: 1 })

if (yield Guard.allows('seeGreetings')) {
  console.log('Hello World!')
}

// ...
```
