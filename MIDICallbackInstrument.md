# MIDICallbackInstrument

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Instrument that triggers functions on MIDI note on/off commands
This is used mostly with the AppleSequencer sending to a MIDIEndpointRef
Another callback instrument, CallbackInstrument
You will need to enable "Background Modes - Audio" in your project for this to work.

``` swift
open class MIDICallbackInstrument: MIDIInstrument 
```

</dd>
</dl>

## Inheritance

[`MIDIInstrument`](./MIDIInstrument)

## Initializers

### `init(midiInputName:callback:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the callback instrument

``` swift
public init(midiInputName: String = "AudioKit Callback Instrument", callback: MIDICallback? = nil) 
```

#### Parameters

  - midiInputName: Name of the instrument's MIDI input
  - callback: Initial callback

</dd>
</dl>

## Properties

### `callback`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

All callbacks that will get triggered by MIDI events

``` swift
open var callback: MIDICallback?
```

</dd>
</dl>

## Methods

### `start(noteNumber:velocity:channel:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Will trigger in response to any noteOn Message

``` swift
open override func start(noteNumber: MIDINoteNumber,
                             velocity: MIDIVelocity,
                             channel: MIDIChannel,
                             timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number being started
  - velocity: MIDI Velocity (0-127)
  - channel: MIDI Channel

</dd>
</dl>

### `stop(noteNumber:channel:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Will trigger in response to any noteOff Message

``` swift
open override func stop(noteNumber: MIDINoteNumber,
                            channel: MIDIChannel,
                            timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number being stopped
  - channel: MIDI Channel
  - offset: MIDI Timestamp

</dd>
</dl>

### `receivedMIDIController(_:value:channel:portID:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Receive a generic controller value

``` swift
open override func receivedMIDIController(_ controller: MIDIByte,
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
open override func receivedMIDIAftertouch(noteNumber: MIDINoteNumber,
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
open override func receivedMIDIAftertouch(_ pressure: MIDIByte,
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
open override func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord,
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
