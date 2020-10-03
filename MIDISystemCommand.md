# MIDISystemCommand

MIDI System Command

``` swift
public enum MIDISystemCommand
```

  - None: Trivial Case

  - sysEx: System Exclusive

  - SongPosition: Song Position

  - SongSelect: Song Selection

  - TuneRequest: Request Tune

  - SysExEnd: End System Exclusive

  - Clock

  - Start

  - Continue

  - Stop

  - ActiveSensing: Active Sensing

  - SysReset: System Reset

## Inheritance

`MIDIByte`, [`MIDIMessage`](./MIDIMessage)

## Enumeration Cases

### `sysEx`

System Exclusive (SysEx)

``` swift
case sysEx
```

### `timeCodeQuarterFrame`

MIDI Time Code Quarter Frame (System Common)

``` swift
case timeCodeQuarterFrame
```

### `songPosition`

Song Position Pointer (System Common)

``` swift
case songPosition
```

### `songSelect`

Song Select (System Common)

``` swift
case songSelect
```

### `tuneRequest`

Tune Request (System Common)

``` swift
case tuneRequest
```

### `sysExEnd`

End System Exclusive (SysEx)

``` swift
case sysExEnd
```

### `clock`

Timing Clock (System Realtime)

``` swift
case clock
```

### `start`

Start (System Realtime)

``` swift
case start
```

### `` `continue` ``

Continue (System Realtime)

``` swift
case `continue`
```

### `stop`

Stop (System Realtime)

``` swift
case stop
```

### `activeSensing`

Active Sensing (System Realtime)

``` swift
case activeSensing
```

### `sysReset`

System Reset (System Realtime)

``` swift
case sysReset
```

## Properties

### `description`

Printable string

``` swift
var description: String
```

### `byte`

System command byte

``` swift
var byte: MIDIByte
```

### `data`

System command data

``` swift
var data: [MIDIByte]
```
