# MIDINode

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A version of Instrument specifically targeted to instruments that
should be triggerable via MIDI or sequenced with the sequencer.

``` swift
open class MIDINode: Node, MIDIListener, NamedNode 
```

</dd>
</dl>

## Inheritance

[`Node`](./Node), [`MIDIListener`](./MIDIListener), [`NamedNode`](./NamedNode)

## Initializers

### `init(node:midiOutputName:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI node

``` swift
public init(node: PolyphonicNode, midiOutputName: String? = nil) 
```

#### Parameters

  - node: A polyphonic node that will be triggered via MIDI
  - midiOutputName: Name of the node's MIDI output

</dd>
</dl>

## Properties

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

## Methods

### `enableMIDI(_:name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Enable MIDI input from a given MIDI client

``` swift
public func enableMIDI(_ midiClient: MIDIClientRef = MIDI.sharedInstance.client,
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

Receive the MIDI note on event

``` swift
public func receivedMIDINoteOn(noteNumber: MIDINoteNumber,
                                   velocity: MIDIVelocity,
                                   channel: MIDIChannel,
                                   portID: MIDIUniqueID? = nil,
                                   timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note number of activated note
  - velocity: MIDI Velocity (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDINoteOff(noteNumber:velocity:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive the MIDI note off event

``` swift
public func receivedMIDINoteOff(noteNumber: MIDINoteNumber,
                                    velocity: MIDIVelocity,
                                    channel: MIDIChannel,
                                    portID: MIDIUniqueID? = nil,
                                    timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note number of released note
  - velocity: MIDI Velocity (0-127) usually speed of release, often 0.
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### `receivedMIDIController(_:value:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a generic controller value

``` swift
public func receivedMIDIController(_ controller: MIDIByte,
                                       value: MIDIByte,
                                       channel: MIDIChannel,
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
public func receivedMIDIAftertouch(noteNumber: MIDINoteNumber,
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
public func receivedMIDIAftertouch(_ pressure: MIDIByte,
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
public func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord,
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
public func receivedMIDIProgramChange(_ program: MIDIByte,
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
public func receivedMIDISystemCommand(_ data: [MIDIByte],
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

### `omniStateChange()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

OMNI State Change - override in subclass

``` swift
public func omniStateChange() 
```

</dd>
</dl>
