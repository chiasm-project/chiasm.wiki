# API Documentation

## Plugins

Defining a plugin is as simple as creating an AMD module that returns a [Model](https://github.com/curran/model). See [runtime unit tests](https://github.com/curran/chiasm/blob/gh-pages/client/tests/runtimeTest.js) for examples of simple plugins.

The simplest possible plugin module looks like this:

```javascript
define(["model"], function (Model){
  return function SimplestPlugin(){
    return Model();
  };
});
```

By default, changes are only propagated from the configuration to components. In cases where user interaction causes changes in components, it is desirable to have those changes propagate back into the configuration. This is so the visualization state resulting from user interactions can be serialized. To enable this, set a special property `publicProperties` to be an array of property names. Each of these properties must have a default value defined on the model returned from the plugin constructor. In cases where the property is optional and is initially not specified, use `Model.None`.

```javascript
define(["model"], function (Model){
  return function SimplestPlugin(){
    return Model({
      publicProperties: ["message"],
      message: Model.None
    });
  };
});
```