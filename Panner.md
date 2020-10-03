# Panner

Stereo Panner

``` swift
public class Panner: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:pan:)`

Initialize this panner node

``` swift
public init(_ input: Node, pan: AUValue = 0)
```

#### Parameters

  - input: Input node to process
  - pan: Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center.

## Properties

### `ComponentDescription`

Unique four-letter identifier "pan2"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `panDef`

Specification details for pan

``` swift
let panDef
```

### `pan`

Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center.

``` swift
var pan: AUValue
```
