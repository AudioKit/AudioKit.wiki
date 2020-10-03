# MIDIInstrument

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A version of Instrument specifically targeted to instruments that
should be triggerable via MIDI or sequenced with the sequencer.

``` swift
open class MIDIInstrument: PolyphonicNode, MIDIListener
```

</dd>
</dl>

## Inheritance

[`PolyphonicNode`](./PolyphonicNode), [`MIDIListener`](./MIDIListener)

## Initializers

### `init(midiInputName:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI Instrument

``` swift
public init(midiInputName: String? = nil)
```

#### Parameters

  - midiInputName: Name of the instrument's MIDI input

</dd>
</dl>

## Properties

### `midiIn`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Input

``` swift
var midiIn
```

</dd>
</dl>

### `name`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Name of the instrument

``` swift
var name = "AudioKit MIDI Instrument"
```

</dd>
</dl>

### `mpeActiveNotes`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Active MPE notes

``` swift
var mpeActiveNotes: [(note: MIDINoteNumber, channel: MIDIChannel)] = []
```

</dd>
</dl>

## Methods

### `enableMIDI(_:name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Enable MIDI input from a given MIDI client

``` swift
open func enableMIDI(_ midiClient: MIDIClientRef = MIDI.sharedInstance.client, name: String = "AudioKit MIDI Instrument")
```

#### Parameters

  - midiClient: A reference to the midi client
  - name: Name to connect with

</dd>
</dl>

### `receivedMIDINoteOn(noteNumber:velocity:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI commands that come in externally

``` swift
open func receivedMIDINoteOn(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, portID: MIDIUniqueID? = nil, offset: MIDITimeStamp = 0)
```

#### Parameters

  - noteNumber: MIDI Note Numbe
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - portID: Incoming MIDI Source
  - offset: Sample accurate timing offset

</dd>
</dl>

### `receivedMIDINoteOff(noteNumber:velocity:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI commands that come in externally

``` swift
open func receivedMIDINoteOff(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, portID: MIDIUniqueID? = nil, offset: MIDITimeStamp = 0)
```

#### Parameters

  - noteNumber: MIDI Note Numbe
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - portID: Incoming MIDI Source
  - offset: Sample accurate timing offset

</dd>
</dl>

### `receivedMIDIController(_:value:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a generic controller value

``` swift
public func receivedMIDIController(_ controller: MIDIByte, value: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - controller: MIDI Controller Number
  - value: Value of this controller
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDIAftertouch(noteNumber:pressure:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive single note based aftertouch event

``` swift
public func receivedMIDIAftertouch(noteNumber: MIDINoteNumber, pressure: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - noteNumber: Note number of touched note
  - pressure: Pressure applied to the note (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDIAftertouch(_:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive global aftertouch

``` swift
public func receivedMIDIAftertouch(_ pressure: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - pressure: Pressure applied (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDIPitchWheel(_:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive pitch wheel value

``` swift
public func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - pitchWheelValue: MIDI Pitch Wheel Value (0-16383)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDIProgramChange(_:channel:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive program change

``` swift
public func receivedMIDIProgramChange(_ program: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDISystemCommand(_:portID:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a MIDI system command (such as clock, SysEx, etc)

``` swift
public func receivedMIDISystemCommand(_ data: [MIDIByte], portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

  - data:       Array of integers

  - portID:     MIDI Unique Port ID

  - offset:     the offset in samples that this event occurs in the buffer

</dd>
</dl>

### `receivedMIDISetupChange()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Setup has changed

``` swift
public func receivedMIDISetupChange()
```

</dd>
</dl>

### `receivedMIDIPropertyChange(propertyChangeInfo:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Object Property has changed

``` swift
public func receivedMIDIPropertyChange(propertyChangeInfo: MIDIObjectPropertyChangeNotification)
```

</dd>
</dl>

### `receivedMIDINotification(notification:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Generic MIDI Notification

``` swift
public func receivedMIDINotification(notification: MIDINotification)
```

</dd>
</dl>

### `start(noteNumber:velocity:channel:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start a note

``` swift
open func start(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, offset: MIDITimeStamp = 0)
```

#### Parameters

  - noteNumber: Note number to play
  - velocity: Velocity at which to play the note (0 - 127)
  - channel: Channel on which to play the note

</dd>
</dl>

### `stop(noteNumber:channel:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop a note

``` swift
open func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel, offset: MIDITimeStamp = 0)
```

#### Parameters

  - noteNumber: Note number to stop
  - channel: Channel on which to stop the note

</dd>
</dl>

### `receivedMIDIProgramChange(_:channel:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive program change

``` swift
open func receivedMIDIProgramChange(_ program: MIDIByte, channel: MIDIChannel, offset: MIDITimeStamp = 0)
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)

</dd>
</dl>
