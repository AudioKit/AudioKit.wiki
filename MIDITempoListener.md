# MIDITempoListener

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A AudioKit midi listener that looks at midi clock messages and calculates a BPM

``` swift
public class MIDITempoListener: NSObject 
```

Usage:

``` 
let tempoListener = MIDITempoListener()
MIDI().addListener(tempoListener)
```

Make your class a MIDITempoObserver and you will receive callbacks when the BPM
changes.

``` 
class YOURCLASS: MIDITempoObserver {
    func receivedTempoUpdate(bpm: BPMType, label: String) {  ... }
    func midiClockFollowerMode() { ... }
    func midiClockLeaderEnabled() { ... }
```

midiClockFollowerMode() informs client that midi clock messages have been received
and the client may not become the clock leader.  The client must stop all
transmission of MIDI clock.

midiClockLeaderEnabled() informs client that midi clock messages have not been seen
in 1.6 seconds and the client is allowed to become the clock leader.

</dd>
</dl>

## Inheritance

[`MIDIListener`](./MIDIListener), `NSObject`

## Initializers

### `init(smoothing:bpmHistoryLimit:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create a BPM Listener

``` swift
public init(smoothing: Float64 = 0.8, bpmHistoryLimit: Int = 3) 
```

This object creates a clockListener: MIDIClockListener
The MIDIClockListener is informed every time there is a clock and it in turn informs its
MIDIBeatObserver's whenever beat events happen.

#### Parameters

  - smoothing: \[0 - 1\] this value controls the tick smoothing and bpm smoothing (currently both are disabled)
  - bpmHistoryLimit: When a bpm is calculated it's stored in a array which is sized by this number. The values in this array are averaged and that is the BPM result that is returned. If you make this number larger, then BPM will change very slowly. If you make this number small, then BPM will change very quickly.

</dd>
</dl>

## Properties

### `clockListener`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Clock listener

``` swift
public var clockListener: MIDIClockListener?
```

</dd>
</dl>

### `srtListener`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

System Real-time Listener

``` swift
public var srtListener 
```

</dd>
</dl>

### `tempoString`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Tempo string

``` swift
public var tempoString: String = ""
```

</dd>
</dl>

### `tempo`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Tempo in "BPM Type"

``` swift
public var tempo: BPMType = 0
```

</dd>
</dl>

### `isIncomingClockActive`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Is the Incoming Clock active?

``` swift
public var isIncomingClockActive = false
```

</dd>
</dl>

## Methods

### `analyze()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Analyze tempo

``` swift
func analyze() 
```

</dd>
</dl>

### `resetClockEventsLeavingOne()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Reset all clock events except the last one

``` swift
func resetClockEventsLeavingOne() 
```

</dd>
</dl>

### `resetClockEventsLeavingHalf()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Reset all clock events leaving half remaining

``` swift
func resetClockEventsLeavingHalf() 
```

</dd>
</dl>

### `resetClockEventsLeavingNone()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Reset all clock events leaving none

``` swift
func resetClockEventsLeavingNone() 
```

</dd>
</dl>

### `receivedMIDISystemCommand(_:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a MIDI system command (such as clock, SysEx, etc)

``` swift
public func receivedMIDISystemCommand(_ data: [MIDIByte], portID: MIDIUniqueID? = nil, timeStamp: MIDITimeStamp? = nil) 
```

  - data:       Array of integers

  - portID:     MIDI Unique Port ID

  - offset:     MIDI Event TimeStamp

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

### `addObserver(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI Tempo Observer

``` swift
public func addObserver(_ observer: MIDITempoObserver) 
```

#### Parameters

  - observer: Tempo observer to add

</dd>
</dl>

### `removeObserver(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove a tempo observer

``` swift
public func removeObserver(_ observer: MIDITempoObserver) 
```

#### Parameters

  - observer: Tempo observer to remove

</dd>
</dl>

### `removeAllObservers()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all tempo observers

``` swift
public func removeAllObservers() 
```

</dd>
</dl>
