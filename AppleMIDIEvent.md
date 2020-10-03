# AppleMIDIEvent

Apple MIDI Event

``` swift
public struct AppleMIDIEvent
```

## Properties

### `time`

Start time

``` swift
var time: MusicTimeStamp
```

### `type`

Event type

``` swift
var type: MusicEventType
```

### `data`

Data contained in the event

``` swift
var data: UnsafeRawPointer?
```

### `dataSize`

Size of data

``` swift
var dataSize: UInt32
```
