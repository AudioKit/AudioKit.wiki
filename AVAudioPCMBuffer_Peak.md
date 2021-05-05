# AVAudioPCMBuffer.Peak

Local maximum containing the time, frame position and  amplitude

``` swift
public struct Peak 
```

## Initializers

### `init()`

Initialize the peak, to be able to use outside of AudioKit

``` swift
public init() 
```

## Properties

### `time`

Time of the peak

``` swift
public var time: Double = 0
```

### `framePosition`

Frame position of the peak

``` swift
public var framePosition: Int = 0
```

### `amplitude`

Peak amplitude

``` swift
public var amplitude: Float = 1
```
