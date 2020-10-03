# RawDataTap

Get the raw data for any node

``` swift
open class RawDataTap: Toggleable
```

## Inheritance

[`Toggleable`](./Toggleable)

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
public init(_ input: Node, bufferSize: UInt32 = 4_096, handler: @escaping Handler)
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - handler: Callback to call when results are available

## Properties

### `bufferSize`

Size of buffer to

``` swift
var bufferSize: UInt32
```

### `data`

Array of Raw data

``` swift
var data: [Float]
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
var isStarted: Bool = false
```

### `bus`

The bus to install the tap onto

``` swift
var bus: Int = 0
```

### `input`

Input node to analyze

``` swift
var input: Node
```

## Methods

### `start()`

Enable the tap on input

``` swift
public func start()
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
