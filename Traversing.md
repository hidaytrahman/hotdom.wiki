## parent(el)
The `parent()` method returns the direct parent element of the selected element.

```javascript
let el = dom.selectById(id);

dom.parent(el)
```


## firstChild(el)
The `firstChild()` method returns the first child element of the selected element.

```javascript
let el = dom.selectById(id);

dom.firstChild(el)
```

## prev(el)
The `prev()` method returns the previous sibling element of the selected element.

```javascript
let el = dom.selectById(id);

dom.prev(el)
```


## next(el)
The `next()` method returns the next sibling element of the selected element.

```javascript
let el = dom.selectById(id);

dom.next(el)
```




## findIn(el, selector)
The `find()` method returns the child element of the selected element.

```javascript
let el = dom.selectByClass(".list-group");

dom.findIn(el, "list-group-item")
```