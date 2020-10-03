# MIDIFileChunk

MIDI File Chunk Protocol

``` swift
public protocol MIDIFileChunk
```

## Requirements

### rawData

All data used to init this chunk

``` swift
var rawData: [MIDIByte]
```

### typeData

The subset of data used to determine type ("MTrk" or "MThd")

``` swift
var typeData: [MIDIByte]
```

### lengthData

The subset of data used to determine chunk length

``` swift
var lengthData: [MIDIByte]
```

### data

The subset of data that contains events, etc

``` swift
var data: [MIDIByte]
```
