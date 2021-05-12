# TimePitch

AudioKit version of Apple's TimePitch Audio Unit

``` swift
public class TimePitch: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:rate:pitch:overlap:)`

Initialize the time pitch node

``` swift
public init(
        _ input: Node,
        rate: AUValue = 1.0,
        pitch: AUValue = 0.0,
        overlap: AUValue = 8.0) 
```

#### Parameters

  - input: Input node to process
  - rate: Rate (rate) ranges from 0.03125 to 32.0 (Default: 1.0)
  - pitch: Pitch (Cents) ranges from -2400 to 2400 (Default: 0.0)
  - overlap: Overlap (generic) ranges from 3.0 to 32.0 (Default: 8.0)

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

Rate (rate) ranges from 0.03125 to 32.0 (Default:​ 1.0)

``` swift
public var rate: AUValue = 1.0 
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted: Bool 
```

### `pitch`

Pitch (Cents) ranges from -2400 to 2400 (Default:​ 0.0)

``` swift
public var pitch: AUValue = 0.0 
```

### `overlap`

Overlap (generic) ranges from 3.0 to 32.0 (Default:​ 8.0)

``` swift
public var overlap: AUValue = 8.0 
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
