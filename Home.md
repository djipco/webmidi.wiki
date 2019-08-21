# WebMidi.js Wiki

This page may grow to include more information but, for now, its sole purpose is to gather suggestions for enhancements which I hate to see linger in the "Issues" section.

## Enhancements planned for v2

* ~~Improve unit tests coverage and setup proper test environment ([Issue #59](https://github.com/djipco/webmidi/issues/59), [#66](https://github.com/djipco/webmidi/issues/66) and [#70](https://github.com/djipco/webmidi/issues/70))~~
* ~~Add support for `nrpn` events on `Input` object.~~

As of August 2019, version 2 is pretty much feature frozen (hotfixes will be published if needed). Version 2.5.x will most likely be the last 2.x version. Work should start soon on version 3 which will be a major overhaul.

## Enhancements planned for v3

* Add `InputChannel` and `OutputChannel` objects ([Issue #20](https://github.com/djipco/webmidi/issues/20))
* Use ES6+ modern syntax and add default export so library can be imported with `import` ([Issue #49](https://github.com/djipco/webmidi/issues/49))
* Add `filter` parameter to allow listening to only a subset of events (e.g. specific controller change or NRPN messages)
* Extend a proper event library to allow for modern event support (probably [djipevents](https://github.com/djipco/djipevents)).
* Implement port `statechange` events (`connected` and `disconnected`)
* Allow sending MSB and LSB at once (where appropriate) when sending control change messages ([Issue #57](https://github.com/djipco/webmidi/issues/57))
* Allow specifying different note durations in `playNote()` ([Issue #75](https://github.com/djipco/webmidi/issues/75)). Consider the creation of a `Note` object?
* Make sure it works with TypeScript in various scenarios ([Issue #82](https://github.com/djipco/webmidi/issues/82)) and add proper type definitions to DefinitelyTyped (perhaps using [dts-gen](https://github.com/Microsoft/dts-gen))
* Create some usage examples (`examples` folder)

## Enhancements to evaluate

* Add official support for Node.js ([Issue #15](https://github.com/djipco/webmidi/issues/15))
* Implement show control protocol subset
* Add explicit support for universal system exclusive messages, real time (0x7F) and non-real time
* Allow `send()` and `sendsysex()` to accept `Uint8Array`
* Calculate time values and make them directly available for `songposition` and `timecode` message
* Drop *grunt* in favor of *parcel*, *rollup* or *webpack* ([Issue #61](https://github.com/djipco/webmidi/issues/61))
* Drop support for Bower ([Issue #60](https://github.com/djipco/webmidi/issues/60))
* Drop the necessity of calling `WebMidi.enable()` (can it, should it do that automatically)
* Add methods for channel mode messages
* Consider usage of pipelining operator for patching webmidi function calls to a sequence: (https://github.com/tc39/proposal-pipeline-operator/blob/master/README.md#introduction) (https://babeljs.io/blog/2019/01/21/7.3.0#smart-pipeline-operator-9179-https-githubcom-babel-babel-pull-9179)
* Consider using middleware approach for making the app pluggable (https://github.com/unbug/js-middleware)

## Enhancements on standby (waiting for upstream)

* Implement `clear()` method when supported upstream ([Issue #52](https://github.com/djipco/webmidi/issues/52))
* Look into the new parameter ([software](https://webaudio.github.io/web-midi-api/#dom-midioptions)) for `requestMIDIAccess`
* Make sure the library responds well with the new requirement to always prompt users and be on hosted on secure origins: [https://www.chromestatus.com/feature/5138066234671104](https://www.chromestatus.com/feature/5138066234671104)

## Proposal for ES6 code-style and file-structure

```javascript
// I like to be explicit in ES6,
// I like named imports
import { a } from "a";

// Why not see what goes in and what 
// goes out at the top?
export c

// Yes, why not use good old named functions
// to make use of hoisting?
export function b() {
  // do stuff
  // ...
}

// Via named exports every function in a 
// file could be tested separately
export function c(){
  d()
}

// async example
async function d() {
  try {
    const result = await giveMeSomePromiseBack()
    //.. do something with the result
    return result
  } catch(error) {
    throw new Error(error)
  }
}

// Save code lines due to destructuring
function x(props) {
  const {
    a: {
      b: {
        c = 0
      }
    }
  } = props
  // do something with c!
}

// Merge objects or arrays by spreading
function something(state){
  const myObject = {
    ...state, 
    importantField: 'importantField'
  }

  const [firstValue, ...rest] = something
}
```  