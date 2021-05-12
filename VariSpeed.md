# VariSpeed

AudioKit version of Apple's VariSpeed Audio Unit

``` swift
public class VariSpeed: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:rate:)`

Initialize the varispeed node

``` swift
public init(_ input: Node, rate: AUValue = 1.0) 
```

#### Parameters

  - input: Input node to process
  - rate: Rate (rate) ranges from 0.25 to 4.0 (Default: 1.0)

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

### `rate`

Rate (rate) ranges form 0.25 to 4.0 (Default:​ 1.0)

``` swift
public var rate: AUValue = 1.0 
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted: Bool 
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
