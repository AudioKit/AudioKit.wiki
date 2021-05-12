# TanhDistortion

Distortion using a modified hyperbolic tangent function.

``` swift
public class TanhDistortion: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:pregain:postgain:positiveShapeParameter:negativeShapeParameter:)`

Initialize this distortion node

``` swift
public init(
        _ input: Node,
        pregain: AUValue = pregainDef.defaultValue,
        postgain: AUValue = postgainDef.defaultValue,
        positiveShapeParameter: AUValue = positiveShapeParameterDef.defaultValue,
        negativeShapeParameter: AUValue = negativeShapeParameterDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - pregain: Determines gain applied to the signal before waveshaping. A value of 1 gives slight distortion.
  - postgain: Gain applied after waveshaping
  - positiveShapeParameter: Shape of the positive part of the signal. A value of 0 gets a flat clip.
  - negativeShapeParameter: Like the positive shape parameter, only for the negative part.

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

### `pregainDef`

Specification details for pregain

``` swift
public static let pregainDef 
```

### `pregain`

Determines gain applied to the signal before waveshaping. A value of 1 gives slight distortion.

``` swift
@Parameter(pregainDef) public var pregain: AUValue
```

### `postgainDef`

Specification details for postgain

``` swift
public static let postgainDef 
```

### `postgain`

Gain applied after waveshaping

``` swift
@Parameter(postgainDef) public var postgain: AUValue
```

### `positiveShapeParameterDef`

Specification details for positiveShapeParameter

``` swift
public static let positiveShapeParameterDef 
```

### `positiveShapeParameter`

Shape of the positive part of the signal. A value of 0 gets a flat clip.

``` swift
@Parameter(positiveShapeParameterDef) public var positiveShapeParameter: AUValue
```

### `negativeShapeParameterDef`

Specification details for negativeShapeParameter

``` swift
public static let negativeShapeParameterDef 
```

### `negativeShapeParameter`

Like the positive shape parameter, only for the negative part.

``` swift
@Parameter(negativeShapeParameterDef) public var negativeShapeParameter: AUValue
```
