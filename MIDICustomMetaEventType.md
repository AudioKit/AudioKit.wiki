# MIDICustomMetaEventType

MIDI Custom Meta Event Type

``` swift
public enum MIDICustomMetaEventType: MIDIByte 
```

## Inheritance

`MIDIByte`

## Enumeration Cases

### `sequenceNumber`

Sequence Number

``` swift
case sequenceNumber = 0x00
```

### `textEvent`

Text Event

``` swift
case textEvent = 0x01
```

### `copyright`

Copyright

``` swift
case copyright = 0x02
```

### `trackName`

Track Name

``` swift
case trackName = 0x03
```

### `instrumentName`

Instrument Name

``` swift
case instrumentName = 0x04
```

### `lyric`

Lyric

``` swift
case lyric = 0x05
```

### `marker`

Marker

``` swift
case marker = 0x06
```

### `cuePoint`

Cue Point

``` swift
case cuePoint = 0x07
```

### `programName`

Program Name

``` swift
case programName = 0x08
```

### `devicePortName`

Device Port Name

``` swift
case devicePortName = 0x09
```

### `metaEvent10`

Meta Event 10

``` swift
case metaEvent10 = 0x0A
```

### `metaEvent12`

Meta Event 12

``` swift
case metaEvent12 = 0x0C
```

### `channelPrefix`

Channel Prefix

``` swift
case channelPrefix = 0x20
```

### `midiPort`

MIDI Port

``` swift
case midiPort = 0x21
```

### `endOfTrack`

End of Track

``` swift
case endOfTrack = 0x2F
```

### `setTempo`

Set Tempo

``` swift
case setTempo = 0x51
```

### `smtpeOffset`

SMTPE Offset

``` swift
case smtpeOffset = 0x54
```

### `timeSignature`

Time Signature

``` swift
case timeSignature = 0x58
```

### `keySignature`

Key Signature

``` swift
case keySignature = 0x59
```

### `sequencerSpecificMetaEvent`

Sequencer Specific Meta Event

``` swift
case sequencerSpecificMetaEvent = 0x7F
```

## Properties

### `description`

Custom event pretty name

``` swift
public var description: String 
```
