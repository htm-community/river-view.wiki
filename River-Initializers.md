In addition to a parser, you can also define an initializer function for your River. This function will be called once on program startup. This allows you to fetch any data you need on startup for your river to run. River View will not complete startup until each river initializer has called back.

To declare an initializer function, instead of your `parse.js` module returning a function, have it return an object.

```javascript
module.exports = {
    initialize: function(callback) {
        // do your initialization here, then callback();
    },
    parse: function(body, options, temporalDataCallback, metaDataCallback) {
    }
};
```

The `parse` function will be the same as described in [Creating a River](Creating-a-River#step-three-write-a-parser).