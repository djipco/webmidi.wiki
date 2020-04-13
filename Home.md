# WebMidi.js Wiki

This page may grow to include more information but, for now, its sole purpose is to gather suggestions for enhancements which I hate to see linger in the "Issues" section.

## Enhancements planned for v2

* ~~Improve unit tests coverage and setup proper test environment ([Issue #59](https://github.com/djipco/webmidi/issues/59), [#66](https://github.com/djipco/webmidi/issues/66) and [#70](https://github.com/djipco/webmidi/issues/70))~~
* ~~Add support for `nrpn` events on `Input` object.~~

As of August 2019, version 2 is pretty much feature frozen (hotfixes will be released if needed). Version 2.5.x will most likely be the last 2.x version. 

## Enhancements for upcoming v3

Work on v3 has started in the **develop** branch. It will be a major overhaul.

* Add `InputChannel` and `OutputChannel` objects ([Issue #20](https://github.com/djipco/webmidi/issues/20))
* ~~Use ES6+ modern syntax and add default export so library can be imported with `import` (Issues [#49](https://github.com/djipco/webmidi/issues/49) and [#89](https://github.com/djipco/webmidi/issues/89))~~
* ~~Move to Rollup for packaging the library ([Issue #61](https://github.com/djipco/webmidi/issues/61))~~
* ~~Drop support for Bower ([Issue #60](https://github.com/djipco/webmidi/issues/60))~~
* Add `filter` parameter to allow listening to only a subset of events (e.g. specific controller change or NRPN messages, discussed in [PR #88](https://github.com/djipco/webmidi/pull/88))
* ~~Extend a proper event library to allow for modern event support (probably [djipevents](https://github.com/djipco/djipevents)).~~
* ~~Implement port `statechange` events (`connected` and `disconnected`)~~
* Allow sending MSB and LSB at once (where appropriate) when sending control change messages ([Issue #57](https://github.com/djipco/webmidi/issues/57))
* Allow specifying different note durations and velocities in `playNote()` when using arrays ([Issue #75](https://github.com/djipco/webmidi/issues/75) and [#90](https://github.com/djipco/webmidi/issues/90)). Consider the creation of a `Note` object?
* Create some usage examples (`examples` folder)
* ~~Make `WebMidi` a singleton (see example [here](https://www.sitepoint.com/javascript-design-patterns-singleton/))~~
* Add a CONTRIBUTING.md file
* Add `statusByte` and `dataBytes` properties to the event triggered when receiving messages ([#109](https://github.com/djipco/webmidi/issues/109))
* Deprecate the ability to send on all channels (default behaviour). This clogs up the MIDI stream and I do not really see a good use case for it.
* ~~WebMidi should dispatch 'enabled' and 'disabled' event~~
* ~~Check that disable() really does disable everything~~
* ~~Add methods for channel mode messages~~
* ~~Implement `clear()` method ([Issue #52](https://github.com/djipco/webmidi/issues/52))~~ [this will automatically work when browsers add support for it).
* ~~Added the new ([software](https://webaudio.github.io/web-midi-api/#dom-midioptions)) parameter for `requestMIDIAccess`~~ [this will automatically work when browsers add support for it).


## Enhancements to evaluate

* Add official support for Node.js ([Issue #15](https://github.com/djipco/webmidi/issues/15))
* Make sure it works with TypeScript in various scenarios ([Issue #82](https://github.com/djipco/webmidi/issues/82)) and add proper type definitions to DefinitelyTyped (perhaps using [dts-gen](https://github.com/Microsoft/dts-gen))
* Implement show control protocol subset
* Add explicit support for universal system exclusive messages, real time (0x7F) and non-real time
* Allow `send()` and `sendsysex()` to accept `Uint8Array`
* Calculate time values and make them directly available for `songposition` and `timecode` message
* Consider usage of pipelining operator for patching webmidi function calls to a sequence: (https://github.com/tc39/proposal-pipeline-operator/blob/master/README.md#introduction) (https://babeljs.io/blog/2019/01/21/7.3.0#smart-pipeline-operator-9179-https-githubcom-babel-babel-pull-9179)
* Consider using middleware approach for making the app pluggable (https://github.com/unbug/js-middleware)
* Add the ability to transpose inputs and outputs
* Add [editorconfig file](https://atom.io/packages/editorconfig)

## Enhancements on standby (waiting for upstream)

* Make sure the library responds well with the new requirement to always prompt users and be on hosted on secure origins: [https://www.chromestatus.com/feature/5138066234671104](https://www.chromestatus.com/feature/5138066234671104)