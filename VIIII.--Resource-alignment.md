# The XV<sup>th</sup> Competing Standard [WIP]

This package defines a common language for "resource management", where the resources come from:

1.  globalThis 
2.  localStorage
3.  sessionStorage
4.  indexedDB
5.  signals
6.  imports

## One-time pull of a single resource: [WIP]


```JavaScript
import {pull} from 'trans-render/XV/pull.js';
const currentVal = pull('indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject');
const currentVals = pull({
        prop1:  'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject',
        prop2:  'localStorage://myKey/mySubObject',
        prop3:  'sessionStorage://myKey/mySubObject'
})
```

## One-time push

```JavaScript
import {pull} from 'trans-render/XV/push.js';
push('indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject', currentVal);
push({
    'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject': prop1,
    'localStorage://myKey/mySubObject': prop2,
    'sessionStorage://myKey/mySubObject': prop3
})
```

The expression 'indexedDB://myDB?.myStore?.myKey' is referred to as the Uniform Source Locator (USL)

## Synchronicity

```JavaScript
import {synch} from 'trans-render/XV/synch.js';
const myObj = {};
const ab = new AbortController();
const am = synch(myObj)
    .with({
        prop1:  'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject',
        prop2:  'localStorage://myKey/mySubObject',
        prop3:  'sessionStorage://myKey/mySubObject'
    }, ab.signal)
    .with({
       prop4:  'globalThis://navigator.userAgentData'
    }, {once: true})
;
//am is "roundabout ready", so for example: 
am.propagator.addEventListener('prop1', e => {
    console.log({e});
});

```

Anytime any of these resources change, myObj will be automatically updated.

The universal subscription is down via postMessage / addEventListiner('message'), where the message is precisely the protocol, e.g. '