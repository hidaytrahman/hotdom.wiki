## hide(el)
The `hide()` method hides the selected elements.
```javascript
let el = dom.select('body');
dom.hide(el);
```


## show(el, visibilityType)
The `show()` method shows the selected elements.

```javascript
let el = dom.select('body');
dom.show(el);
```

**optionalparameter visibilityType**
| params      | Description |
| ----------- | ----------- |
| block      | Default       |
| flex   | Applies `flex`        |
| inline   | Applies `inline-block`        |

```javascript
let el = dom.select('body');
dom.show(el, 'flex');
```

Note: It has a higher priority!