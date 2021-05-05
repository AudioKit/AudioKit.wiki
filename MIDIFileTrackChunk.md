# MIDIFileTrackChunk

MIDI File Track Chunk

``` swift
public struct MIDIFileTrackChunk: MIDIFileChunk 
```

## Inheritance

[`MIDIFileChunk`](./MIDIFileChunk)

## Initializers

### `init?(data:)`

Initialize from a raw data array

``` swift
public init?(data: [MIDIByte]) 
```

#### Parameters

  - data: Array of MIDI Bytes

## Properties

### `rawData`

Raw data as array of MIDI Bytes

``` swift
public let rawData: [MIDIByte]
```

### `chunkEvents`

Array of chunk events

``` swift
public var chunkEvents: [MIDIFileChunkEvent] 
```
