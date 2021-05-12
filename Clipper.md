# Clipper

Clips a signal to a predefined limit, in a "soft" manner, using one of three methods.

``` swift
public class Clipper: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:limit:)`

Initialize this clipper node

``` swift
public init(
        _ input: Node,
        limit: AUValue = limitDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - limit: Threshold / limiting value.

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

### `limitDef`

Specification details for limit

``` swift
public static let limitDef 
```

### `limit`

Threshold / limiting value.

``` swift
@Parameter(limitDef) public var limit: AUValue
```
