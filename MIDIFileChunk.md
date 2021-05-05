# MIDIFileChunk

MIDI File Chunk Protocol

``` swift
public protocol MIDIFileChunk 
```

## Default Implementations

### `isValid`

Is valid chunk

``` swift
var isValid: Bool 
```

### `isNotValid`

Is not a valid chunk

``` swift
var isNotValid: Bool 
```

### `isTypeValid`

Is chunk type valid?

``` swift
var isTypeValid: Bool 
```

### `isLengthValid`

Is length valid?

``` swift
var isLengthValid: Bool 
```

### `length`

Length of file chunk

``` swift
var length: Int 
```

### `typeData`

Type data

``` swift
var typeData: [MIDIByte] 
```

### `lengthData`

Length data

``` swift
var lengthData: [MIDIByte] 
```

### `data`

Raw data

``` swift
var data: [MIDIByte] 
```

### `type`

Chunk type

``` swift
var type: MIDIFileChunkType? 
```

### `isHeader`

Is Header

``` swift
var isHeader: Bool 
```

### `isTrack`

Is Track

``` swift
var isTrack: Bool 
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

### init?(data:​)

Initialize with data

``` swift
init?(data: [MIDIByte])
```

#### Parameters

  - data: MIDI Byte array
