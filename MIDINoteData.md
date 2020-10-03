# MIDINoteData

Struct holding revelant data for MusicTrackManager note events

``` swift
public struct MIDINoteData: CustomStringConvertible, Equatable
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init(noteNumber:velocity:channel:duration:position:)`

Initialize the MIDI Note Data

``` swift
public init(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, duration: Duration, position: Duration)
```

#### Parameters

  - noteNumber: MID Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - duration: Note duration
  - position: Note position as a duration from the start

## Properties

### `noteNumber`

MIDI Note Number

``` swift
var noteNumber: MIDINoteNumber
```

### `velocity`

MIDI Velocity

``` swift
var velocity: MIDIVelocity
```

### `channel`

MIDI Channel

``` swift
var channel: MIDIChannel
```

### `duration`

Note duration

``` swift
var duration: Duration
```

### `position`

Note position as a duration from the start

``` swift
var position: Duration
```

### `description`

Pretty printout

``` swift
var description: String
```
