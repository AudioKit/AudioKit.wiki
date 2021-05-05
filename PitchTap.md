# PitchTap

Tap to do pitch tracking on any node.
start() will add the tap, and stop() will remove it.

``` swift
public class PitchTap: BaseTap 
```

## Inheritance

[`BaseTap`](./BaseTap)

## Nested Type Aliases

### `Handler`

Callback type

``` swift
public typealias Handler = ([Float], [Float]) -> Void
```

## Initializers

### `init(_:bufferSize:handler:)`

Initialize the pitch tap

``` swift
public init(_ input: Node, bufferSize: UInt32 = 4_096, handler: @escaping Handler) 
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - handler: Callback to call on each analysis pass

## Properties

### `amplitude`

Detected amplitude (average of left and right channels)

``` swift
public var amplitude: Float 
```

### `leftPitch`

Detected frequency of left channel

``` swift
public var leftPitch: Float 
```

### `rightPitch`

Detected frequency of right channel

``` swift
public var rightPitch: Float 
```

## Methods

### `stop()`

Stop detecting pitch

``` swift
override public func stop() 
```

### `doHandleTapBlock(buffer:at:)`

Overide this method to handle Tap in derived class

``` swift
override public func doHandleTapBlock(buffer: AVAudioPCMBuffer, at time: AVAudioTime) 
```

#### Parameters

  - buffer: Buffer to analyze
  - time: Unused in this case
