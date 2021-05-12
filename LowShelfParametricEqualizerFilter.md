# LowShelfParametricEqualizerFilter

This is an implementation of Zoelzer's parametric equalizer filter.

``` swift
public class LowShelfParametricEqualizerFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cornerFrequency:gain:q:)`

Initialize this equalizer node

``` swift
public init(
        _ input: Node,
        cornerFrequency: AUValue = cornerFrequencyDef.defaultValue,
        gain: AUValue = gainDef.defaultValue,
        q: AUValue = qDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - cornerFrequency: Corner frequency.
  - gain: Amount at which the corner frequency value shall be changed. A value of 1 is a flat response.
  - q: Q of the filter. sqrt(0.5) is no resonance.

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

### `cornerFrequencyDef`

Specification details for cornerFrequency

``` swift
public static let cornerFrequencyDef 
```

### `cornerFrequency`

Corner frequency.

``` swift
@Parameter(cornerFrequencyDef) public var cornerFrequency: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

Amount at which the corner frequency value shall be changed. A value of 1 is a flat response.

``` swift
@Parameter(gainDef) public var gain: AUValue
```

### `qDef`

Specification details for q

``` swift
public static let qDef 
```

### `q`

Q of the filter. sqrt(0.5) is no resonance.

``` swift
@Parameter(qDef) public var q: AUValue
```
