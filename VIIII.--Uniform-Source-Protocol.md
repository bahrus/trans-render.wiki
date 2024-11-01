# The XV<sup>th</sup> Competing Standard [WIP]

This package defines a common language for "resource management", where the resources come from:

1.  globalThis (?)
2.  localStorage
3.  sessionStorage
4.  indexedDB
5.  signals (?)
6.  imports (?)

## One-time pull of a single resource:

```JavaScript
import {get} from 'trans-render/XV/get.js';
const currentVal = get('indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject');
```

## One-time pull of multiple resources: [TODO]

```JavaScript
import {grab} from 'trans-render/XV/grab.js';
const currentVals = grab({
    prop1:  'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject',
    prop2:  'localStorage://myKey/mySubObject',
    prop3:  'sessionStorage://myKey/mySubObject'
});
```

## One-time push of single resource: [TODO]

```JavaScript
import {set} from 'trans-render/XV/set.js';
await set('indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject', currentVal);
```

## One-time push of multiple resources:

```JavaScript
const values = {
    prop1: 'hello',
};
stow({
    values, 
    mapping: {
        prop1:  'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject',
        prop2:  'localStorage://myKey/mySubObject',
        prop3:  'sessionStorage://myKey/mySubObject'
    }
});
```

The expression 'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject' is referred to as the Uniform Source Locator (USL).  The part before ?. is the Uniform Source Protocol (USP).

## Synchronicity [TODO]

```JavaScript
import {synch} from 'trans-render/XV/synch.js';
const myObj = {};
const ab = new AbortController();
const am = synch(myObj)
    .with({
        prop1:  'indexedDB://myDB/myStore/myKey?.mySubject?.mySubSubObject',
        prop2:  'localStorage://myKey/mySubObject',
        prop3:  'sessionStorage://myKey/mySubObject'
    }, {signal: ab.signal, twoWay: true})
    .with({
       prop4:  'globalThis://navigator.userAgentData'
    }, {once: true})
;
//am is "roundabout ready", so for example: 
am.propagator.addEventListener('prop1', e => {
    console.log({e});
});

```

Creates getters and setters.  By default, for indexedDB, does not duplicate the storing in the memory of the main thread.  Local storage is cached if it is JSON data (highly likely) on a device with > 1 g memory.

Anytime any of these resources change, myObj will be automatically updated.  If twoWay is true, then the synchronization goes in the opposite direction as well.

The universal subscription is done via postMessage / addEventListener('message'), where the message is precisely the USP, e.g. 'indexedDB://myDB/myStore/myKey'

[<= Directed Scoped Specifiers](VIII.--Directed-Scoped-Specifiers-(DSS)) [=> ASMR of the DOM](X.--ASMR-of-the-DOM)  