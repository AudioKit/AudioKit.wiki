# MIDIEvent

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A container for the values that define a MIDI event

``` swift
public struct MIDIEvent: MIDIMessage, Equatable 
```

</dd>
</dl>

## Inheritance

`Equatable`, [`MIDIMessage`](./MIDIMessage)

## Initializers

### `init(packet:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI Event from a MIDI Packet

``` swift
public init(packet: MIDIPacket) 
```

#### Parameters

  - packet: MIDIPacket that is potentially a known event type

</dd>
</dl>

### `init(data:timeStamp:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI Event from a raw MIDIByte packet (ie. from Bluetooth)

``` swift
public init(data: [MIDIByte], timeStamp: MIDITimeStamp? = nil) 
```

#### Parameters

  - data: \[MIDIByte\] bluetooth packet
  - timeStamp: MIDI Timestamp

</dd>
</dl>

### `init(command:byte1:byte2:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI Event from a system command message

``` swift
public init(command: MIDISystemCommand, byte1: MIDIByte, byte2: MIDIByte? = nil) 
```

#### Parameters

  - command: MIDI System Command
  - byte1: First data byte
  - byte2: Second data byte

</dd>
</dl>

### `init(noteOn:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create note on event

``` swift
public init(noteOn noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel) 
```

#### Parameters

  - noteNumber: MIDI Note number
  - velocity: MIDI Note velocity (0-127)
  - channel: Channel on which the note appears

</dd>
</dl>

### `init(noteOff:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create note off event

``` swift
public init(noteOff noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel) 
```

#### Parameters

  - noteNumber: MIDI Note number
  - velocity: MIDI Note velocity (0-127)
  - channel: Channel on which the note appears

</dd>
</dl>

### `init(programChange:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create program change event

``` swift
public init(programChange data: MIDIByte, channel: MIDIChannel) 
```

#### Parameters

  - data: Program change byte
  - channel: Channel on which the program change appears

</dd>
</dl>

### `init(controllerChange:value:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create controller event

``` swift
public init(controllerChange controller: MIDIByte, value: MIDIByte, channel: MIDIChannel) 
```

#### Parameters

  - controller: Controller number
  - value: Value of the controller
  - channel: Channel on which the controller value has changed

</dd>
</dl>

## Properties

### `data`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal data

``` swift
public var data 
```

</dd>
</dl>

### `positionInBeats`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Position data - used for events parsed from a MIDI file

``` swift
public var positionInBeats: Double?
```

</dd>
</dl>

### `offset`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Offset within a buffer. Used mostly in receiving events from an au sequencer

``` swift
public var offset: MIDITimeStamp?
```

</dd>
</dl>

### `timeStamp`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

TimeStamp from packet. Used mostly in receiving packets live

``` swift
public var timeStamp: MIDITimeStamp?
```

</dd>
</dl>

### `description`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Pretty printout

``` swift
public var description: String 
```

</dd>
</dl>

### `internalPackets`

<dl>
<dt><code>!os(tvOS), swift(>=5.2)</code></dt>
<dd>

Internal MIDIByte-sized packets - in development / not used yet

``` swift
public var internalPackets: [[MIDIByte]] 
```

</dd>
</dl>

### `length`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

The length in bytes for this MIDI message (1 to 3 bytes)

``` swift
public var length: Int 
```

</dd>
</dl>

### `status`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Status

``` swift
public var status: MIDIStatus? 
```

</dd>
</dl>

### `command`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

System Command

``` swift
public var command: MIDISystemCommand? 
```

</dd>
</dl>

### `channel`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Channel

``` swift
public var channel: MIDIChannel? 
```

</dd>
</dl>

### `noteNumber`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Note Number

``` swift
public var noteNumber: MIDINoteNumber? 
```

</dd>
</dl>

### `pitchbendAmount`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Representation of the pitchBend data as a MIDI word 0-16383

``` swift
public var pitchbendAmount: MIDIWord? 
```

</dd>
</dl>

## Methods

### `midiEventsFrom(packetListPointer:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of MIDI events from a MIDI packet list poionter

``` swift
public static func midiEventsFrom(packetListPointer: UnsafePointer<MIDIPacketList>) -> [MIDIEvent] 
```

</dd>
</dl>

### `generateFrom(bluetoothData:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Generate array of MIDI events from Bluetooth data

``` swift
public static func generateFrom(bluetoothData: [MIDIByte]) -> [MIDIEvent] 
```

</dd>
</dl>
