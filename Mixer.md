# Mixer

AudioKit version of Apple's Mixer Node. Mixes a variadic list of Nodes.

``` swift
public class Mixer: Node, NamedNode 
```

## Inheritance

[`NamedNode`](./NamedNode), [`Node`](./Node)

## Initializers

### `init(volume:name:)`

Initialize the mixer node with no inputs, to be connected later

``` swift
public init(volume: AUValue = 1.0, name: String? = nil) 
```

### `init(_:name:)`

Initialize the mixer node with multiple inputs

``` swift
public convenience init(_ inputs: Node..., name: String? = nil) 
```

#### Parameters

  - inputs: A variadic list of Nodes
  - name: Optional name of the mixer

### `init(_:name:)`

Initialize the mixer node with multiple inputs

``` swift
public convenience init(_ inputs: [Node], name: String? = nil) 
```

#### Parameters

  - inputs: An array of Nodes
  - name: Optional name of the mixer

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode
```

### `name`

Name of the node

``` swift
open var name = "(unset)"
```

### `volume`

Output Volume (Default 1), values above 1 will have gain applied

``` swift
public var volume: AUValue = 1.0 
```

### `pan`

Output Pan (-1 to 1, Default 0 = center)

``` swift
public var pan: AUValue = 0 
```

### `isStarted`

Determine if the mixer is serving any output or if it is stopped.

``` swift
public var isStarted: Bool 
```

## Methods

### `addInput(_:)`

Add input to the mixer

``` swift
public func addInput(_ node: Node) 
```

#### Parameters

  - node: Node to add

### `hasInput(_:)`

Is this node already connected?

``` swift
public func hasInput(_ node: Node) -> Bool 
```

#### Parameters

  - node: Node to check

### `removeInput(_:)`

Remove input from the mixer
If this is last input's connection,
input will be detached from the engine.

``` swift
public func removeInput(_ node: Node) 
```

#### Parameters

  - node: Node to remove

### `removeAllInputs()`

Remove all inputs from the mixer
Inputs where this mixer is their last connection
will be detached from the engine.

``` swift
public func removeAllInputs() 
```

### `resizeInputBussesArray(requiredSize:)`

Resize underlying AVAudioMixerNode input busses array to accommodate for required count of inputs.

``` swift
public func resizeInputBussesArray(requiredSize: Int) -> Int 
```

``` 
let desiredInputCount = 5
let allowedCount = mixer.resizeInputBussesArray(requiredSize: desiredInputCount)
// allowedCount is now 5 or less
```

If engine has already started, underlying AVAudioMixerNode won't resize its input busses
array when new input nodes are added into it, which may eventually cause a crash.

Use this function to avoid that and resize input busses array manually before adding new inputs to the mixer.

If the current busses array size is less than required, it will attempt to resize the array.
Otherwise, no changes will be made.

If engine has not yet started, you shouldn't need to use this function.

#### Parameters

  - requiredSize: how many input busses you need in the mixer

#### Returns

new input busses array size or its current size in case it's less than required and resize failed, or can't be done.
