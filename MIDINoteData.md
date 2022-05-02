# MIDINoteData

Struct holding relevant data for MusicTrackManager note events

``` swift
public struct MIDINoteData: CustomStringConvertible, Equatable 
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init(noteNumber:velocity:channel:duration:position:)`

Initialize the MIDI Note Data

``` swift
public init(noteNumber: MIDINoteNumber,
                velocity: MIDIVelocity,
                channel: MIDIChannel,
                duration: Duration,
                position: Duration) 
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
public var noteNumber: MIDINoteNumber
```

### `velocity`

MIDI Velocity

``` swift
public var velocity: MIDIVelocity
```

### `channel`

MIDI Channel

``` swift
public var channel: MIDIChannel
```

### `duration`

Note duration

``` swift
public var duration: Duration
```

### `position`

Note position as a duration from the start

``` swift
public var position: Duration
```

### `description`

Pretty printout

``` swift
public var description: String 
```
