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
@objc public static var tuningTable 
```

### `midiInstrument`

MIDI Instrument

``` swift
open var midiInstrument: AVAudioUnitMIDIInstrument?
```

## Methods

### `play(noteNumber:velocity:frequency:channel:)`

Play a sound corresponding to a MIDI note with frequency

``` swift
open func play(noteNumber: MIDINoteNumber,
                   velocity: MIDIVelocity,
                   frequency: AUValue,
                   channel: MIDIChannel = 0) 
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

### `stop(noteNumber:channel:)`

Stop a sound corresponding to a MIDI note

``` swift
open func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number

### `scheduleMIDIEvent(event:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Schedule an event with an offset

``` swift
public func scheduleMIDIEvent(event: MIDIEvent, offset: UInt64) 
```

#### Parameters

  - event: MIDI Event to schedule
  - offset: Time in samples

</dd>
</dl>
