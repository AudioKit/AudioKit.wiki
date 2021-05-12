# PinkNoise

Faust-based pink noise generator

``` swift
public class PinkNoise: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(amplitude:)`

Initialize this noise node

``` swift
public init(
        amplitude: AUValue = amplitudeDef.defaultValue
    ) 
```

#### Parameters

  - amplitude: Amplitude. (Value between 0-1).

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

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude. (Value between 0-1).

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```
