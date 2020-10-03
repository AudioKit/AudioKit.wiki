# AmplitudeTap

Tap to do amplitude analysis on any node.
start() will add the tap, and stop() will remove it.

``` swift
public class AmplitudeTap: Toggleable
```

## Inheritance

[`Toggleable`](./Toggleable)

## Initializers

### `init(_:bufferSize:handler:)`

Initialize the amplitude

``` swift
public init(_ input: Node, bufferSize: UInt32 = 1_024, handler: @escaping (Float) -> Void = { _ in })
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - handler: Code to call with new amplitudes

## Properties

### `bufferSize`

Buffer size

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

Node to analyze

``` swift
var input: Node?
```

### `amplitude`

Detected amplitude (average of left and right channels

``` swift
var amplitude: Float
```

### `leftAmplitude`

Detected left channel amplitude

``` swift
var leftAmplitude: Float
```

### `rightAmplitude`

Detected right channel amplitude

``` swift
var rightAmplitude: Float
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

Remove the tap and nil out the input reference
this is important in regard to retain cycles on your input node

``` swift
public func dispose()
```
