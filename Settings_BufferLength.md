# Settings.BufferLength

Enum of available buffer lengths
from Shortest:​ 2 power 5 samples (32 samples = 0.7 ms @ 44100 kz)
to Longest:​ 2 power 12 samples (4096 samples = 92.9 ms @ 44100 Hz)

``` swift
public enum BufferLength: Int, CaseIterable 
```

## Inheritance

`CaseIterable`, `Int`

## Initializers

### `init?(bufferSizeInSamples:)`

Initialize the buffer length with a specific size in samples

``` swift
public init?(bufferSizeInSamples: UInt) 
```

## Enumeration Cases

### `shortest`

Shortest:​ 32 samples = 0.7 ms @ 44100 kz

``` swift
case shortest = 5
```

### `veryShort`

Very Short:​ 64 samples

``` swift
case veryShort = 6
```

### `short`

Short:​ 128 samples

``` swift
case short = 7
```

### `medium`

Medium:​ 256 samples

``` swift
case medium = 8
```

### `long`

Long:​ 512 samples

``` swift
case long = 9
```

### `veryLong`

Very Long:​ 1024 samples

``` swift
case veryLong = 10
```

### `huge`

Huge:​ 2048 samples

``` swift
case huge = 11
```

### `longest`

Longest:​ 4096 samples = 92.9 ms @ 44100 Hz

``` swift
case longest = 12
```

## Properties

### `samplesCount`

The buffer Length expressed as number of samples

``` swift
public var samplesCount: AVAudioFrameCount 
```

### `duration`

The buffer Length expressed as a duration in seconds

``` swift
public var duration: Double 
```
