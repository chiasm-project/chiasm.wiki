# API Documentation

## Plugins

Defining a basic plugin is as simple as creating an AMD module that returns a [Model](https://github.com/curran/model). See [runtime unit tests](https://github.com/curran/chiasm/blob/gh-pages/client/tests/runtimeTest.js) for examples of simple plugins.

The simplest possible plugin module looks like this:

```javascript
define(["model"], function (Model){
  return function MyPlugin(){
    return Model();
  };
});
```

By default, changes are only propagated from the configuration to components. In cases where user interaction causes changes in components, it is desirable to have those changes propagate back into the configuration. This is so the visualization state resulting from user interactions can be serialized. To enable this, set a special property `publicProperties` to be an array of property names. Each of these properties must have a default value defined on the model returned from the plugin constructor. In cases where the property is optional and is initially not specified, use `Model.None`.

```javascript
define(["model"], function (Model){
  return function MyPlugin(){
    return Model({
      publicProperties: ["message"],
      message: Model.None
    });
  };
});
```

A reference to the containing runtime is passed into the plugin constructor. This has a `div` property, which is the container DOM element passed into the runtime constructor. Here's how you can use the DOM and create elements associated with the plugin.

```javascript
define(["model"], function (Model){
  return function MyPlugin(runtime){
    var model = Model({
      publicProperties: ["message"],
      message: Model.None,
      textBox: runtime.div.appendChild("textarea")
    });
    model.when(["textarea", "message"], function(textarea, message){
      textarea.innerHTML = message;
    });
    return model;
  };
});
```

To avoid memory leaks and unused DOM, plugins should define a `destroy` method on the returned model, which will be invoked by the runtime when the component is removed from the configuration. 

```javascript
define(["model"], function (Model){
  return function MyPlugin(runtime){
    var model = Model({
      publicProperties: ["message"],
      message: Model.None
    });

    var textBox = runtime.div.appendChild("textarea");

    model.when("message", function(message){
      textBox.innerHTML = message;
    });

    model.destroy = function(){
      runtime.div.removeChild(textBox)
    };

    return model;
  };
});
```

This is what a complete plugin looks like.