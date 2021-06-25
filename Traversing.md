## parent(el)
The `parent()` method returns the direct parent element of the selected element.

```javascript
let el = dom.selectById(id);

dom.parent(el)
```

## findIn(el, selector)
The `find()` method returns the child element of the selected element.

```javascript
let el = dom.selectByClass(".list-group");

dom.findIn(el, "list-group-item")
```