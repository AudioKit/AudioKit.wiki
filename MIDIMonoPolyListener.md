# MIDIMonoPolyListener

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

This class probably needs to support observers as well
so that a client may be able to be notified of state changes

``` swift
public class MIDIMonoPolyListener: NSObject 
```

This class is constructed to be subclassed.

Subclasses can override monoPolyChange() to observe changes

MIDI Mono Poly Listener is a generic object but  should be used as an MIDIListener

</dd>
</dl>

## Inheritance

[`MIDIListener`](./MIDIListener), `NSObject`

## Initializers

### `init(mono:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize in mono or poly

``` swift
public init(mono: Bool = true) 
```

#### Parameters

  - mono: Mono mode, for poly set to false

</dd>
</dl>

## Methods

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

### `monoPolyChanged()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Function called when mono poly mode has changed

``` swift
public func monoPolyChanged() 
```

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
