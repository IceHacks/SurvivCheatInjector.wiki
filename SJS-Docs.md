SJS (SurvivJS).

```js
sjs = {
  scope: gameScope,
  plugins: {
    add: function, // add plugin
    get: function, // get plugin by name
    remove: function // remove by name
  },
  curPlayer: gameScope[...],
  game: {
    guns: {},
    items: {},
    data: {},
    ...
  },
  version,
  input: {
    press: function, // press a key
    aim: function, // aim at a local point
    mousePos: {x: 0, y: 0}
  }
}
```