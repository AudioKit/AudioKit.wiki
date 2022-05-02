# RawDataTap

Get the raw data for any node

``` swift
open class RawDataTap: BaseTap 
```

## Inheritance

[`BaseTap`](./BaseTap)

## Nested Type Aliases

### `Handler`

Callback type

``` swift
public typealias Handler = ([Float]) -> Void
```

## Initializers

### `init(_:bufferSize:handler:)`

Initialize the raw data tap

``` swift
public init(_ input: Node, bufferSize: UInt32 = 1_024, handler: @escaping Handler = { _ in }) 
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - handler: Callback to call when results are available

## Properties

### `data`

Array of Raw data

``` swift
open var data: [Float]
```

## Methods

### `doHandleTapBlock(buffer:at:)`

Override this method to handle Tap in derived class

``` swift
override open func doHandleTapBlock(buffer: AVAudioPCMBuffer, at time: AVAudioTime) 
```

#### Parameters

  - buffer: Buffer to analyze
  - time: Unused in this case

### `stop()`

Remove the tap on the input

``` swift
override public func stop() 
```
