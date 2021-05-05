# MIDISystemCommand

MIDI System Command

``` swift
public enum MIDISystemCommand: MIDIByte, MIDIMessage 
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
case sysEx = 0xF0
```

### `timeCodeQuarterFrame`

MIDI Time Code Quarter Frame (System Common)

``` swift
case timeCodeQuarterFrame = 0xF1
```

### `songPosition`

Song Position Pointer (System Common)

``` swift
case songPosition = 0xF2
```

### `songSelect`

Song Select (System Common)

``` swift
case songSelect = 0xF3
```

### `tuneRequest`

Tune Request (System Common)

``` swift
case tuneRequest = 0xF6
```

### `sysExEnd`

End System Exclusive (SysEx)

``` swift
case sysExEnd = 0xF7
```

### `clock`

Timing Clock (System Realtime)

``` swift
case clock = 0xF8
```

### `start`

Start (System Realtime)

``` swift
case start = 0xFA
```

### `` `continue` ``

Continue (System Realtime)

``` swift
case `continue` = 0xFB
```

### `stop`

Stop (System Realtime)

``` swift
case stop = 0xFC
```

### `activeSensing`

Active Sensing (System Realtime)

``` swift
case activeSensing = 0xFE
```

### `sysReset`

System Reset (System Realtime)

``` swift
case sysReset = 0xFF
```

## Properties

### `description`

Printable string

``` swift
public var description: String 
```

### `byte`

System command byte

``` swift
public var byte: MIDIByte 
```

### `data`

System command data

``` swift
public var data: [MIDIByte] 
```
