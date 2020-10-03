# MIDISysExMessage

MIDI System Exclusive Message

``` swift
public struct MIDISysExMessage: MIDIMessage
```

## Inheritance

[`MIDIMessage`](./MIDIMessage)

## Initializers

### `init?(bytes:)`

Initialize with bytes

``` swift
public init?(bytes: [MIDIByte])
```

#### Parameters

  - bytes: MIDI Bytes

## Properties

### `data`

Data in bytes

``` swift
let data: [MIDIByte]
```

### `length`

Length of sysex message

``` swift
let length: Int
```

### `description`

Pretty printout

``` swift
var description: String
```
