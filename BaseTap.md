# BaseTap

Base class for AudioKit taps using AVAudioEngine installTap

``` swift
open class BaseTap: Toggleable 
```

## Inheritance

[`Toggleable`](./Toggleable)

## Initializers

### `init(_:bufferSize:)`

``` swift
public init(_ input: Node, bufferSize: UInt32) 
```

  - parameter bufferSize: Size of buffer to analyze
  - parameter handler: Callback to call

## Properties

### `bufferSize`

Size of buffer to analyze

``` swift
public private(set) var bufferSize: UInt32
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public private(set) var isStarted: Bool = false
```

### `bus`

The bus to install the tap onto

``` swift
public var bus: Int = 0 
```

### `input`

Input node to analyze

``` swift
public var input: Node 
```

## Methods

### `start()`

Enable the tap on input

``` swift
public func start() 
```

### `doHandleTapBlock(buffer:at:)`

Overide this method to handle Tap in derived class

``` swift
open func doHandleTapBlock(buffer: AVAudioPCMBuffer, at time: AVAudioTime) 
```

### `stop()`

Remove the tap on the input

``` swift
public func stop() 
```

### `dispose()`

remove the tap and nil out the input reference
this is important in regard to retain cycles on your input node

``` swift
public func dispose() 
```
