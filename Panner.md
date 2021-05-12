# Panner

Stereo Panner

``` swift
public class Panner: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:pan:)`

Initialize this panner node

``` swift
public init(
        _ input: Node,
        pan: AUValue = panDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - pan: Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center.

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

### `panDef`

Specification details for pan

``` swift
public static let panDef 
```

### `pan`

Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center.

``` swift
@Parameter(panDef) public var pan: AUValue
```
