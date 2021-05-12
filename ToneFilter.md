# ToneFilter

A first-order recursive low-pass filter with variable frequency response.

``` swift
public class ToneFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:halfPowerPoint:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        halfPowerPoint: AUValue = halfPowerPointDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - halfPowerPoint: Response curve's half-power point, in Hertz. Half power is defined as peak power / root 2.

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

### `halfPowerPointDef`

Specification details for halfPowerPoint

``` swift
public static let halfPowerPointDef 
```

### `halfPowerPoint`

Response curve's half-power point, in Hertz. Half power is defined as peak power / root 2.

``` swift
@Parameter(halfPowerPointDef) public var halfPowerPoint: AUValue
```
