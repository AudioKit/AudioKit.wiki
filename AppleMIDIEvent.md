# AppleMIDIEvent

Apple MIDI Event

``` swift
public struct AppleMIDIEvent 
```

## Properties

### `time`

Start time

``` swift
public var time: MusicTimeStamp
```

### `type`

Event type

``` swift
public var type: MusicEventType
```

### `data`

Data contained in the event

``` swift
public var data: UnsafeRawPointer?
```

### `dataSize`

Size of data

``` swift
public var dataSize: UInt32
```
