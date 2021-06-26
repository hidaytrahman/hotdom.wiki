## select(selector)
The `select()` method returns the selected element based on the selector.

Note: It works same as `querySelector()` method

```javascript
const foo = dom.select('.foo');
```

## selectByClass(className)
The `selectByClass()` method returns the selected element.

Note: No need to add a dot.

```javascript
const foo = dom.selectByClass('foo');
```

## selectById(idName)
The `selectById()` method returns the selected element based on id.

Note: No need to add a #

```javascript
const foo = dom.selectById('foo');
```