# About
A plugin should be a class.

## Metadata
Metadata goes inside the `Plugin` class and is used for the UI.
```js
this.meta = {
  name: "pluginName",
  desc: "pluginDescription",
  opts: [], // Plugin UI Options,
  hide: false // Whether it should be hidden from the UI
}
```

## Options
Options let users interact with the plugin. They go inside the `Plugin` class.
```js
this.options = {
  option: 100
}
```
### Adding UI to an Option
Adding UI to an option is crucial if you want users to change these values. The UI goes inside the `this.meta.opts` array.
```js
...
opts: [
  {
    name: "option", // The variable name (`this.options[opts[0].name]`)
    type: "number", // Can be "boolean" or "number"
    props: { // Properties for if the type is "number"
      min: 0,
      max: 100
    },
    color: false, // Set to true if your "number" should be converted to "hex" for display
    display: {
      name: "An Option", // Display name
      desc: "something"
    }
  }
]
...
```

## `this.prototype.run`
A function called every canvas update.

## `this.prototype.stop`
A function called when the user disables the plugin. (You must implement this yourself. Only if you need it). Used for clearing canvases.

## `this.prototype.end`
A function called when the game ends or is reset. Used for clearing canvases.

## `this.enabled`
You must create a getter and setter for the `this.enabled` variable (or rename `this._enabled` to `this.enabled` if you don't need it)

## Example Plugin
Pardon my ES6.

```js
(() => {
    var Plugin = class {
        constructor() {
            this.meta = {
                name: "name",
                desc: "local | builtin | ./files/plugins/example.js",
                opts: [
                    
                ]
            };
            this.options = {
                
            };
            this.shouldRun = true;
            this.enabled = true;
        }
    };

    sjs.plugins.add(new Plugin());
})();
```