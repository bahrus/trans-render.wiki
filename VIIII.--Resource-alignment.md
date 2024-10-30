# The XV<sup>th</sup> Standard [WIP]

This package defines a common language for "resource management", where the resources come from:

1.  globalThis 
2.  localStorage
3.  sessionStorage
4.  indexedDB
5.  signals
6.  imports

## One-time pull of a single resource: [WIP]


```JavaScript
import {pull} from 'trans-render/env/pull.js';
const currentVal = pull('indexedDB://myDB?.myStore?.myKey');
```


```JavaScript
import {align} from 'trans-render/env/align.js';
const myObj = {};
const ab = new AbortController();
align(myObj)
    .with({
        prop1:  'indexedDB://myDB?.myStore?.myKey',
        prop2:  'localStorage://myKey?.mySubObject',
        prop3:  'sessionStorage://myKey?.mySubObject',
    }, ab.signal)
    .with({
       prop4:  'globalThis://navigator.userAgentData'
    }, {once: true})
;

```