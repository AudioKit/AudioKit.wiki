# Mixer

AudioKit version of Apple's Mixer Node. Mixes a varaiadic list of Nodes.

``` swift
public class Mixer: Node, Toggleable
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(volume:)`

Initialize the mixer node with no inputs, to be connected later

``` swift
public init(volume: AUValue = 1.0)
```

### `init(_:)`

Initialize the mixer node with multiple inputs

``` swift
public convenience init(_ inputs: Node)
```

#### Parameters

  - inputs: A variadic list of Nodes

### `init(_:)`

Initialize the mixer node with multiple inputs

``` swift
public convenience init(_ inputs: [Node])
```

#### Parameters

  - inputs: An array of Nodes

## Properties

### `volume`

Output Volume (Default 1)

``` swift
var volume: AUValue = 1.0
```

### `pan`

Output Pan (Default 0 = center)

``` swift
var pan: AUValue = 1.0
```

### `isStarted`

Determine if the mixer is serving any output or if it is stopped.

``` swift
var isStarted: Bool
```

## Methods

### `start()`

Function to start, play, or activate the node, all do the same thing

``` swift
public func start()
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
public func stop()
```

### `addInput(_:)`

Add input to the mixer

``` swift
public func addInput(_ node: Node)
```

#### Parameters

  - node: Node to add

### `removeInput(_:)`

Remove input from the mixer

``` swift
public func removeInput(_ node: Node)
```

#### Parameters

  - node: Node to remove
