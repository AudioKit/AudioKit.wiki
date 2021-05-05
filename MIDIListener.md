# MIDIListener

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Listener protocol

``` swift
public protocol MIDIListener 
```

</dd>
</dl>

## Default Implementations

### `isEqualTo(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equality test

``` swift
func isEqualTo(_ listener: MIDIListener) -> Bool 
```

#### Parameters

  - listener: Another listener

</dd>
</dl>

## Requirements

### receivedMIDINoteOn(noteNumber:​velocity:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive the MIDI note on event

``` swift
func receivedMIDINoteOn(noteNumber: MIDINoteNumber,
                            velocity: MIDIVelocity,
                            channel: MIDIChannel,
                            portID: MIDIUniqueID?,
                            timeStamp: MIDITimeStamp?)
```

#### Parameters

  - noteNumber: MIDI Note number of activated note
  - velocity: MIDI Velocity (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDINoteOff(noteNumber:​velocity:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive the MIDI note off event

``` swift
func receivedMIDINoteOff(noteNumber: MIDINoteNumber,
                             velocity: MIDIVelocity,
                             channel: MIDIChannel,
                             portID: MIDIUniqueID?,
                             timeStamp: MIDITimeStamp?)
```

#### Parameters

  - noteNumber: MIDI Note number of released note
  - velocity: MIDI Velocity (0-127) usually speed of release, often 0.
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDIController(\_:​value:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a generic controller value

``` swift
func receivedMIDIController(_ controller: MIDIByte,
                                value: MIDIByte,
                                channel: MIDIChannel,
                                portID: MIDIUniqueID?,
                                timeStamp: MIDITimeStamp?)
```

#### Parameters

  - controller: MIDI Controller Number
  - value: Value of this controller
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDIAftertouch(noteNumber:​pressure:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive single note based aftertouch event

``` swift
func receivedMIDIAftertouch(noteNumber: MIDINoteNumber,
                                pressure: MIDIByte,
                                channel: MIDIChannel,
                                portID: MIDIUniqueID?,
                                timeStamp: MIDITimeStamp?)
```

#### Parameters

  - noteNumber: Note number of touched note
  - pressure: Pressure applied to the note (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDIAftertouch(\_:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive global aftertouch

``` swift
func receivedMIDIAftertouch(_ pressure: MIDIByte,
                                channel: MIDIChannel,
                                portID: MIDIUniqueID?,
                                timeStamp: MIDITimeStamp?)
```

#### Parameters

  - pressure: Pressure applied (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDIPitchWheel(\_:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive pitch wheel value

``` swift
func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord,
                                channel: MIDIChannel,
                                portID: MIDIUniqueID?,
                                timeStamp: MIDITimeStamp?)
```

#### Parameters

  - pitchWheelValue: MIDI Pitch Wheel Value (0-16383)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDIProgramChange(\_:​channel:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive program change

``` swift
func receivedMIDIProgramChange(_ program: MIDIByte,
                                   channel: MIDIChannel,
                                   portID: MIDIUniqueID?,
                                   timeStamp: MIDITimeStamp?)
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - timeStamp: MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDISystemCommand(\_:​portID:​timeStamp:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a MIDI system command (such as clock, SysEx, etc)

``` swift
func receivedMIDISystemCommand(_ data: [MIDIByte],
                                   portID: MIDIUniqueID?,
                                   timeStamp: MIDITimeStamp?)
```

  - data:       Array of integers

  - portID:     MIDI Unique Port ID

  - offset:     MIDI Event TimeStamp

</dd>
</dl>

### receivedMIDISetupChange()

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Setup has changed

``` swift
func receivedMIDISetupChange()
```

</dd>
</dl>

### receivedMIDIPropertyChange(propertyChangeInfo:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Object Property has changed

``` swift
func receivedMIDIPropertyChange(propertyChangeInfo: MIDIObjectPropertyChangeNotification)
```

</dd>
</dl>

### receivedMIDINotification(notification:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Generic MIDI Notification

``` swift
func receivedMIDINotification(notification: MIDINotification)
```

</dd>
</dl>
