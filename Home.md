# WebMidi.js Wiki

This page may grow to include more information but, for now, its sole purpose is to gather suggestions for enhancements which I hate to see linger in the "Issues" section.

## Enhancements

* Add `InputChannel` and `OutputChannel` objects ([Issue #20](https://github.com/djipco/webmidi/issues/20))
* Add official support for Node.js ([Issue #15](https://github.com/djipco/webmidi/issues/15))
* Add default export so library can be imported with `import` ([Issue #49](https://github.com/djipco/webmidi/issues/49))
* Implement `clear()` method when supported upstream ([Issue #52](https://github.com/djipco/webmidi/issues/52))
* Allow sending MSB and LSB at once (where appropriate) when sending control change messages ([Issue #57](https://github.com/djipco/webmidi/issues/57))
* Add methods for channel mode messages
* Implement port `statechange` events (`connected` and `disconnected`)
* Implement show control protocol subset
* Look into the new parameter ([software](https://webaudio.github.io/web-midi-api/#dom-midioptions)) for requestMIDIAccess
* Allow listening for specific controller change messages
* Add support for `once()`
* Add explicit support for universal system exclusive messages, real time (0x7F) and non-real time
* Allow `send()` and `sendsysex()` to accept `Uint8Array`
* Calculate time values and make them directly available for `songposition` and `timecode` message
* Improve unit tests coverage and setup proper test environment ([Issue #59](https://github.com/djipco/webmidi/issues/59))
* Evaluate dropping *grunt* in favor of *parcel*, *rollup* or *webpack* ([Issue #61](https://github.com/djipco/webmidi/issues/61))
* Evaluate dropping support for Bower ([Issue #60](https://github.com/djipco/webmidi/issues/60))
* Evaluate the necessity of calling `WebMidi.enable()`, should it do that automatically
* Implement a better testing architecture ([Issue #66](https://github.com/djipco/webmidi/issues/66) and [#70](https://github.com/djipco/webmidi/issues/70))
* Use ES6+ modern syntax 


https://github.com/djipco/webmidi/issues/70