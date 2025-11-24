According to MVP and goat chatGPT, python is not suitable for real-time audio processing. It is fine for working out ideas though and for committing effects to a timeline.

After talking to a computer music student of the university in Graz, I got recommended to look into the following languages.
I marked those **bold** which might be an option for our project.

* Supercollider (good for real-time audio generation and modification, though less useful for a DAW-style app)
* Gen / MaxMSP (Paid! Like a modular DSP sandbox, integrated into Ableton Live. Not useful for backend of an app)
* Puredata (Open Source alternative to Max, useful for prototyping and trying out ideas.)
* **JUCE** (immensely powerful, based on C++ with additions for live music manipulation. Might be overkill for our project.)
* **Faust** [added by ChatGPT]: "DSP shader for audio", can export to many different languages, good for building effects
* **Web** [#1 reco by ChatGPT]: Build a web app for live audio mangling. Browsers are surprisingly powerful for that - can use Vue and **WebAudio** tools like AudioWorklet, Wavesurfer.js, Tone.js, BPMN.js, Peak.js (packages that do things like rendering, decoding, real-time effects). MAIN ISSUE: latency due to browser app!


For UI:

* **Vue** (easily-built user interfaces, integrates very well into web-based apps)
* Javascript
* Godot (works very well for audio applications and supports WebAssembly and C++ modules)


Essential book:

* DAFX (https://www.amazon.de/DAFX-Digital-Effects-Udo-Zölzer/dp/0470665998)
recommended by the music student




-----------------------------


I did some more consulting of ChatGPT and arrived at a basic question: What is more important, audio quality or UI experience?

UI -> Build an actual app using Godot, it's quite intuitive and is based on event handling like game engines do it
Fun & Audio quality -> build a web app and use WebAudio structure for good-sounding effects. Only runs in browsers!

-----------------------------

Some more info about WebAudio:

This environment features a graphical user interface that can be used to easily build apps. There, effects like filters, panning, distortion etc are already available. But you can also write these effects yourself using the AudioWorklets package. This allows building DSP on a per-sample basis and basically gives infinite control.