# PolyphonicNode

Bare bones implementation of Polyphonic protocol

``` swift
open class PolyphonicNode: Node, Polyphonic
```

## Inheritance

[`Node`](./Node), [`Polyphonic`](./Polyphonic)

## Properties

### `tuningTable`

Global tuning table used by PolyphonicNode (Node classes adopting Polyphonic protocol)

``` swift
var tuningTable
```

### `midiInstrument`

MIDI Instrument

``` swift
var midiInstrument: AVAudioUnitMIDIInstrument?
```

## Methods

### `play(noteNumber:velocity:frequency:channel:)`

Play a sound corresponding to a MIDI note with frequency

``` swift
open func play(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, frequency: AUValue, channel: MIDIChannel = 0)
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - frequency: Play this frequency

### `play(noteNumber:velocity:channel:)`

Play a sound corresponding to a MIDI note

``` swift
open func play(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel = 0)
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity

### `stop(noteNumber:)`

Stop a sound corresponding to a MIDI note

``` swift
open func stop(noteNumber: MIDINoteNumber)
```

#### Parameters

  - noteNumber: MIDI Note Number
