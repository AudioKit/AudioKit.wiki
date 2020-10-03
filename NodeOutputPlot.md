# NodeOutputPlot

Plot the output from any node in an signal processing graph

``` swift
public class NodeOutputPlot: EZAudioPlot
```

By default this plots the output of engine.output

## Inheritance

`EZAudioPlot`

## Initializers

### `init?(coder:)`

Required coder-based initialization (for use with Interface Builder)

``` swift
public required init?(coder aDecoder: NSCoder)
```

#### Parameters

  - coder: NSCoder

### `init(_:frame:bufferSize:)`

Initialize the plot with the output from a given node and optional plot size

``` swift
public init(_ input: Node, frame: CGRect = CGRect.zero, bufferSize: Int = 1_024)
```

#### Parameters

  - input: Node from which to get the plot data
  - width: Width of the view
  - height: Height of the view

## Properties

### `isConnected`

Keep track of connection

``` swift
var isConnected = false
```

### `isNotConnected`

Avoiding bangs

``` swift
var isNotConnected: Bool
```

### `node`

Node to plot

``` swift
var node: Node
```

## Methods

### `setupNode(_:)`

Set up node

``` swift
public func setupNode(_ input: Node)
```

#### Parameters

  - input: Input node

### `pause()`

Pause plot

``` swift
public func pause()
```

### `resume()`

Resume plot

``` swift
public func resume()
```

### `removeTap()`

Remove the tap

``` swift
public func removeTap()
```

### `start()`

Start the plot

``` swift
public func start()
```
