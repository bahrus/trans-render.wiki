This package provides first-class support for non-visual web components.

There are numerous scenarios where we want to build a component and not impose any rendering library performance penalty.  They generally fall into one of these four scenarios and counting:

1.  "Web Components as a Service":  Providing a timer component or some other non visual functionality.
2.  Providing a wrapper around a third-party client-side library that does its own rendering.  Like a charting library. 
3.  Providing a wrapper around server-rendered content.
4.  "Web Components as an Organism".  Providing a viewModel from raw data that serves as a non-visual "brain" component that handles all the difficult JavaScript logic, and that is all.  Other non-visual components transmit updates from the 'brain" component to peripheral visual components, and dispatch updates back up to the "brain" component.  All contained within a large single web component (the body).  Kind of the same as 1, but with a little more context.

Let's take a look at one such web component, built with *O*:

```Typescript
import {O, OConfig} from 'trans-render/froop/O.js';
import {Actions, AllProps, EventTargetProps, PAP} from './types';
import {getNextValOfLoop} from 'trans-render/positractions/getNextValOfLoop.js';
import {dispatchEvent} from 'trans-render/positractions/dispatchEvent.js';

export class TimeTicker extends O implements Actions{
    static override config: OConfig<AllProps, Actions, EventTargetProps> = {
        name: 'time-ticker',
        propDefaults:{
            ticks: 0,
            idx: -1,
            duration: 1_000,
            enabled: true,
            loop: false,
            wait: true,
        },
        propInfo:{
            enabled:{
                dry: false,
                parse: true,
            },
            disabled: {
                type: 'Boolean',

            },
            item:{
                type: 'Object',
                ro: true,
            },
            items: {
                type: 'Object',
                parse: true,
                attrName: 'items'
            },
            loop:{
                type: 'Boolean',
                parse: true,
                attrName: 'loop'
            },
            repeat:{
                type: 'Number',
                parse: true,
                attrName: 'repeat',
            },
            ticks: {
                ro: true,
            },
            timeEmitterAC: {
                ro: true,
            },
            timeEmitter:  {
                ro: true,
            },
            wait: {
                type: 'Boolean',
                parse: true,
                attrName: 'wait'
            }
        },
        actions:{
            start:{
                ifAllOf: ['duration'],
                ifNoneOf: ['disabled']
            },
            rotateItem: {
                ifKeyIn: ['repeat', 'loop', 'idx'],
                ifAllOf: ['items'],
                ifNoneOf: ['disabled']
            },
            stop: {
                ifAllOf: ['disabled', 'timeEmitterAC']
            }
        },
        compacts: {
            enabled_to_disabled: 'negate'
        },
        handlers: {
            timeEmitter_to_incTicks_on: 'value-changed'
        },
        positractions: [
            {
                do: 'getNextValOfLoop',
                ifAllOf: ['ticks'],
                pass: ['idx', 0, 'repeat', 1, true],
                assignTo: ['idx'],
            },
            {
                do: 'de',
                ifKeyIn: ['idx'],
                pass: ['$0', '`value-changed`']
            }
        ]
        
    }
    de = dispatchEvent;
    getNextValOfLoop = getNextValOfLoop;

    async start(self: this){
        const {timeEmitterAC: oldController, ticks: oldTicks, duration} = self;
        let ticks = oldTicks;
        if(oldController !== undefined){
            ticks = 0;
            oldController.abort();
        }
        const timeEmitterAC = new AbortController();
        const {TimeEmitter} = await import('./TimeEmitter.js');
        const timeEmitter = new TimeEmitter(duration, timeEmitterAC.signal);
        return {
            timeEmitterAC,
            ticks,
            timeEmitter
        } as PAP;
    }

    incTicks(self: this){
        const {ticks: oldTicks} = self
        return {
            ticks: oldTicks + 1
        } as PAP;
    }

    stop(self: this){
        const {timeEmitterAC: oldController} = self;
        oldController!.abort();
        return {
            timeEmitterAC: undefined
        } as PAP;
    }

    rotateItem(self: this){
        const {idx, items} = self;
        return {
            item: (items && items.length > idx && idx > -1) ? items[idx] : undefined,
        }
    }

}

export interface TimeTicker extends AllProps{}
```

