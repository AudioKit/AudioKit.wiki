# MIDIStatus

MIDI Status Message

``` swift
public struct MIDIStatus: MIDIMessage 
```

## Inheritance

[`MIDIMessage`](./MIDIMessage)

## Initializers

### `init(type:channel:)`

Initialize as a type on a channel

``` swift
public init(type: MIDIStatusType, channel: MIDIChannel) 
```

#### Parameters

  - type: MIDI Status Type
  - channel: MIDI Channel

### `init(command:)`

Initialize as a system command

``` swift
public init(command: MIDISystemCommand) 
```

#### Parameters

  - command: MIDI System Command

### `init?(byte:)`

Initialize with a status byte

``` swift
public init?(byte: MIDIByte) 
```

#### Parameters

  - byte: MIDI Status byte

## Properties

### `data`

Status message data

``` swift
public var data: [MIDIByte] 
```

### `byte`

Status byte

``` swift
public var byte: MIDIByte
```

### `type`

Status type

``` swift
public var type: MIDIStatusType? 
```

### `channel`

MIDI Channel

``` swift
public var channel: MIDIChannel 
```

### `description`

Printable string

``` swift
public var description: String 
```

### `length`

Length of the message in bytes

``` swift
public var length: Int 
```
