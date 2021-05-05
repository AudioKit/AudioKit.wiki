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
public let data: [MIDIByte]
```

### `length`

Length of sysex message

``` swift
public let length: Int
```

### `description`

Pretty printout

``` swift
public var description: String 
```
