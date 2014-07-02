The core classes are contained in the AudioKit/Core Classes folder and include:

* AKFoundation: This header file contains all the includes you might need for any AudioKit file
* AKManager: The manager controls all the interaction with the base audio generation system, Csound.
* AKOrchestra: This is the set of instruments available to play.
* AKInstrument: This is one sound generator or processor which has its own controllable pproperties.
* AKNote: This is an instance of a instrument sound that may have separate properties to the instrument (for instance a guitar note has its own frequency from other simultaneous guitar notes).
 
We also include here the time-classes:

* AKEvent: An event that can be created and triggered at any time.
* AKSequence: A series of events.

and finally the MIDI classes are here too:

* AKMidi
* AKMidiListener

[[Properties]] and [[Parameters]] may also be considered core classes, and they might move here in the future but for now they are in their own folders.