# TanhDistortion

Distortion using a modified hyperbolic tangent function.

``` swift
public class TanhDistortion: Node, AudioUnitContainer, Tappable, Toggleable
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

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
public init(_ input: Node, pregain: AUValue = 2.0, postgain: AUValue = 0.5, positiveShapeParameter: AUValue = 0.0, negativeShapeParameter: AUValue = 0.0)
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
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `pregainDef`

Specification details for pregain

``` swift
let pregainDef
```

### `pregain`

Determines gain applied to the signal before waveshaping. A value of 1 gives slight distortion.

``` swift
var pregain: AUValue
```

### `postgainDef`

Specification details for postgain

``` swift
let postgainDef
```

### `postgain`

Gain applied after waveshaping

``` swift
var postgain: AUValue
```

### `positiveShapeParameterDef`

Specification details for positiveShapeParameter

``` swift
let positiveShapeParameterDef
```

### `positiveShapeParameter`

Shape of the positive part of the signal. A value of 0 gets a flat clip.

``` swift
var positiveShapeParameter: AUValue
```

### `negativeShapeParameterDef`

Specification details for negativeShapeParameter

``` swift
let negativeShapeParameterDef
```

### `negativeShapeParameter`

Like the positive shape parameter, only for the negative part.

``` swift
var negativeShapeParameter: AUValue
```
