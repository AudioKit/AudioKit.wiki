# MIDIInstrument

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A version of Instrument specifically targeted to instruments that
should be triggerable via MIDI or sequenced with the sequencer.

``` swift
open class MIDIInstrument: Node, MIDIListener, NamedNode 
```

</dd>
</dl>

## Inheritance

[`MIDIListener`](./MIDIListener), [`NamedNode`](./NamedNode), [`Node`](./Node)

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

### `connections`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Connected nodes

``` swift
public var connections: [Node] 
```

</dd>
</dl>

### `avAudioNode`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

The internal AVAudioEngine AVAudioNode

``` swift
public var avAudioNode: AVAudioNode
```

</dd>
</dl>

### `midiIn`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Input

``` swift
open var midiIn 
```

</dd>
</dl>

### `name`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Name of the instrument

``` swift
open var name = "(unset)"
```

</dd>
</dl>

### `mpeActiveNotes`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Active MPE notes

``` swift
open var mpeActiveNotes: [(note: MIDINoteNumber, channel: MIDIChannel)] = []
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
open func enableMIDI(_ midiClient: MIDIClientRef = MIDI.sharedInstance.client,
                         name: String? = nil) 
```

#### Parameters

  - midiClient: A reference to the midi client
  - name: Name to connect with

</dd>
</dl>

### `receivedMIDINoteOn(noteNumber:velocity:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI commands that come in externally

``` swift
open func receivedMIDINoteOn(noteNumber: MIDINoteNumber,
                                 velocity: MIDIVelocity,
                                 channel: MIDIChannel,
                                 portID: MIDIUniqueID? = nil,
                                 timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - portID: Incoming MIDI Source
  - offset: Sample accurate timing offset

</dd>
</dl>

### `receivedMIDINoteOff(noteNumber:velocity:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI commands that come in externally

``` swift
open func receivedMIDINoteOff(noteNumber: MIDINoteNumber,
                                  velocity: MIDIVelocity,
                                  channel: MIDIChannel,
                                  portID: MIDIUniqueID? = nil,
                                  timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - portID: Incoming MIDI Source
  - offset: Sample accurate timing offset

</dd>
</dl>

### `receivedMIDIController(_:value:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a generic controller value

``` swift
open func receivedMIDIController(_ controller: MIDIByte,
                                     value: MIDIByte, channel: MIDIChannel,
                                     portID: MIDIUniqueID? = nil,
                                     timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - controller: MIDI Controller Number
  - value: Value of this controller
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDIAftertouch(noteNumber:pressure:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive single note based aftertouch event

``` swift
open func receivedMIDIAftertouch(noteNumber: MIDINoteNumber,
                                     pressure: MIDIByte,
                                     channel: MIDIChannel,
                                     portID: MIDIUniqueID? = nil,
                                     timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: Note number of touched note
  - pressure: Pressure applied to the note (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDIAftertouch(_:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive global aftertouch

``` swift
open func receivedMIDIAftertouch(_ pressure: MIDIByte,
                                     channel: MIDIChannel,
                                     portID: MIDIUniqueID? = nil,
                                     timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - pressure: Pressure applied (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDIPitchWheel(_:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive pitch wheel value

``` swift
open func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord,
                                     channel: MIDIChannel,
                                     portID: MIDIUniqueID? = nil,
                                     timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - pitchWheelValue: MIDI Pitch Wheel Value (0-16383)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDIProgramChange(_:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive program change

``` swift
open func receivedMIDIProgramChange(_ program: MIDIByte,
                                        channel: MIDIChannel,
                                        portID: MIDIUniqueID? = nil,
                                        timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDISystemCommand(_:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a MIDI system command (such as clock, SysEx, etc)

``` swift
open func receivedMIDISystemCommand(_ data: [MIDIByte],
                                        portID: MIDIUniqueID? = nil,
                                        timeStamp: MIDITimeStamp? = nil) 
```

  - data:       Array of integers

  - portID:     MIDI Unique Port ID

  - offset:     MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDISetupChange()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Setup has changed

``` swift
open func receivedMIDISetupChange() 
```

</dd>
</dl>

### `receivedMIDIPropertyChange(propertyChangeInfo:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Object Property has changed

``` swift
open func receivedMIDIPropertyChange(propertyChangeInfo: MIDIObjectPropertyChangeNotification) 
```

</dd>
</dl>

### `receivedMIDINotification(notification:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Generic MIDI Notification

``` swift
open func receivedMIDINotification(notification: MIDINotification) 
```

</dd>
</dl>

### `start(noteNumber:velocity:channel:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start a note

``` swift
open func start(noteNumber: MIDINoteNumber,
                    velocity: MIDIVelocity,
                    channel: MIDIChannel,
                    timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: Note number to play
  - velocity: Velocity at which to play the note (0 - 127)
  - channel: Channel on which to play the note

</dd>
</dl>

### `stop(noteNumber:channel:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop a note

``` swift
open func stop(noteNumber: MIDINoteNumber,
                   channel: MIDIChannel,
                   timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: Note number to stop
  - channel: Channel on which to stop the note

</dd>
</dl>

### `receivedMIDIProgramChange(_:channel:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive program change

``` swift
open func receivedMIDIProgramChange(_ program: MIDIByte,
                                        channel: MIDIChannel,
                                        timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)

</dd>
</dl>
