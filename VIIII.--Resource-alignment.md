# The 15th Standard

This package defines a common language for "resource management", where the resources come from:

1.  globalThis 
2.  localStorage
3.  sessionStorage
4.  indexedDB

```JavaScript
import {align} from 'trans-render/align.js;
const myObj = {};
const ab = new AbortController();
align(myObj)
    .with({
        prop1: indexedDB://myDB?.myStore?.myKey,
        prop2:  localStorage://myKey?.mySubObject,
        prop3:  sessionStorage://myKey?.mySubObject,
    }, ab.signal)
    .with({
       prop4:  globalThis://navigator.userAgentData
    }, {once: true})
;

```