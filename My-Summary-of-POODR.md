Welcome to the poodr wiki!

```javascript
var classExample = {
  binded: function(){ console.info(this) }.bind(this),
  unBinded: function(){ console.info(this) }
}

classExample.binded();
// => Window {external: Object, chrome: Object, document: document, React: Object, ReactDOM: Object…}

classExample.unBinded();
// => Object { binded: function(){ console.info(this) }.bind(this), unBinded: function(){ console.info(this) }}
```