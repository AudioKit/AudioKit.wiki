# MIDICustomMetaEvent

MIDI Custom Meta Event

``` swift
public struct MIDICustomMetaEvent: MIDIMessage
```

## Inheritance

[`MIDIMessage`](./MIDIMessage)

## Initializers

### `init?(data:)`

Initialize with data

``` swift
public init?(data: [MIDIByte])
```

#### Parameters

  - data: Array of MIDI bytes

## Properties

### `positionInBeats`

Position data - used for events parsed from a MIDI file

``` swift
var positionInBeats: Double?
```

### `data`

Event data

``` swift
let data: [MIDIByte]
```

### `type`

Event type

``` swift
let type: MIDICustomMetaEventType
```

### `length`

Event length

``` swift
let length: Int
```

### `description`

Printable string

``` swift
var description: String
```

### `name`

Event name as retrieve from the data suffix

``` swift
var name: String?
```
