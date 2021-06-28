__loadScript()__

The `loadScript()` loads js file dynamically.

It returns a promise.

Takes `path-of-file` as an argument and loads file dynamically.

Example:
```javascript
import { loadScript } from 'hotdom'

// replace path with your own
loadScript('https://code.jquery.com/ui/1.12.1/jquery-ui.min.js)
 .then(() => {

 }).catch(() => console.error('Something went wrong.'));

```


__getUrlParameter()__

The `getUrlParameter()` returns value of matched key.

Takes `key` as an argument and returns the value of matched key

Example:
```javascript
import { getUrlParameter } from 'hotdom'

// https://foo.com/?name=hidy
const params = getUrlParameter('name'); // hidy

```



__convertArrToObj()__

The `convertArrToObj()` returns value of matched key.

Takes `key` as an argument and returns the value of matched key

Example:
```javascript
import { convertArrToObj} from 'hotdom'

const params = convertArrToObj(myArr);

```