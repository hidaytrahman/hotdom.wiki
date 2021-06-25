## Manipulate Classes

### addClass(el, cls, callback)
The addClass() method adds class names to the selected elements.

This method does not remove existing class attributes

```javascript
const foo = dom.selectById('foo');

dom.addClass(foo, 'new-class');
```

With callback (Optional)
```javascript
const foo = dom.selectById('foo');

dom.addClass(foo, 'new-class', () => {
 console.log('new-class has been added);
});
```


### removeClass(el, cls)
The removeClass() method removes class names from the selected elements.

```javascript
const foo = dom.selectById('foo');

dom.removeClass(foo, 'new-class');
```


### toggleClass(el, cls)
The toggleClass() method toggles between adding and removing class names from the selected elements.

```javascript
const foo = dom.selectById('foo');

dom.toggleClass(foo, 'active');
```


### hasClass(el, cls)
The hasClass() method checks if any of the selected elements have a specified class name.

```javascript
const foo = dom.selectById('foo');

dom.hasClass(foo, 'active');
```



