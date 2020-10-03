# PitchTap

Tap to do pitch tracking on any node.
start() will add the tap, and stop() will remove it.

``` swift
public class PitchTap: Toggleable
```

## Inheritance

[`Toggleable`](./Toggleable)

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

### `bufferSize`

Size of buffer to analyze

``` swift
var bufferSize: UInt32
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

### `amplitude`

Detected amplitude (average of left and right channels)

``` swift
var amplitude: Float
```

### `leftPitch`

Detected frequency of left channel

``` swift
var leftPitch: Float
```

### `rightPitch`

Detected frequency of right channel

``` swift
var rightPitch: Float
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
