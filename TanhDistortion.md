# TanhDistortion

Distortion using a modified hyperbolic tangent function.

``` swift
public class TanhDistortion: Node, AudioUnitContainer, Toggleable 
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:pregain:postgain:positiveShapeParameter:negativeShapeParameter:)`

Initialize this distortion node

``` swift
public init(
        _ input: Node,
        pregain: AUValue = 2.0,
        postgain: AUValue = 0.5,
        positiveShapeParameter: AUValue = 0.0,
        negativeShapeParameter: AUValue = 0.0
        ) 
```

#### Parameters

  - input: Input node to process
  - pregain: Determines gain applied to the signal before waveshaping. A value of 1 gives slight distortion.
  - postgain: Gain applied after waveshaping
  - positiveShapeParameter: Shape of the positive part of the signal. A value of 0 gets a flat clip.
  - negativeShapeParameter: Like the positive shape parameter, only for the negative part.

## Properties

### `ComponentDescription`

Unique four-letter identifier "dist"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `pregainDef`

Specification details for pregain

``` swift
public static let pregainDef 
```

### `pregain`

Determines gain applied to the signal before waveshaping. A value of 1 gives slight distortion.

``` swift
@Parameter public var pregain: AUValue
```

### `postgainDef`

Specification details for postgain

``` swift
public static let postgainDef 
```

### `postgain`

Gain applied after waveshaping

``` swift
@Parameter public var postgain: AUValue
```

### `positiveShapeParameterDef`

Specification details for positiveShapeParameter

``` swift
public static let positiveShapeParameterDef 
```

### `positiveShapeParameter`

Shape of the positive part of the signal. A value of 0 gets a flat clip.

``` swift
@Parameter public var positiveShapeParameter: AUValue
```

### `negativeShapeParameterDef`

Specification details for negativeShapeParameter

``` swift
public static let negativeShapeParameterDef 
```

### `negativeShapeParameter`

Like the positive shape parameter, only for the negative part.

``` swift
@Parameter public var negativeShapeParameter: AUValue
```
