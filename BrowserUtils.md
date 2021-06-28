__getLocalStorage(key)__

The `getLocalStorage()` returns localStorage value of matched key.

Takes localStorage `key` as an argument.

Example:
```javascript
import { getLocalStorage} from 'hotdom'

const bar = getLocalStorage('foo');

```

__getSessionStorage(key)__

The `getSessionStorage()` returns sessionStorage value of matched key.

Takes getSessionStorage`key` as an argument.

Example:
```javascript
import { getSessionStorage} from 'hotdom'

const bar = getSessionStorage('foo');

```


__isIE()__

The `isIE()` returns true for IE browsers.

Example:
```javascript
import { isIE} from 'hotdom'

const isDumbIE = isIE(); // returns boolean

```


__getLang()__

The `getLang()` returns system language.

Example:
```javascript
import { getLang} from 'hotdom'

const lang = getLang(); // en-US

```