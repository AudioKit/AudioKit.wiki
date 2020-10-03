# Settings.BufferLength

Enum of available buffer lengths
from Shortest:​ 2 power 5 samples (32 samples = 0.7 ms @ 44100 kz)
to Longest:​ 2 power 12 samples (4096 samples = 92.9 ms @ 44100 Hz)

``` swift
public enum BufferLength
```

## Inheritance

`Int`

## Enumeration Cases

### `shortest`

Shortest:​ 32 samples = 0.7 ms @ 44100 kz

``` swift
case shortest
```

### `veryShort`

Very Short:​ 64 samples

``` swift
case veryShort
```

### `short`

Short:​ 128 samples

``` swift
case short
```

### `medium`

Medium:​ 256 samples

``` swift
case medium
```

### `long`

Long:​ 512 samples

``` swift
case long
```

### `veryLong`

Very Long:​ 1024 samples

``` swift
case veryLong
```

### `huge`

Huge:​ 2048 samples

``` swift
case huge
```

### `longest`

Longest:​ 4096 samples = 92.9 ms @ 44100 Hz

``` swift
case longest
```

## Properties

### `samplesCount`

The buffer Length expressed as number of samples

``` swift
var samplesCount: AVAudioFrameCount
```

### `duration`

The buffer Length expressed as a duration in seconds

``` swift
var duration: Double
```
