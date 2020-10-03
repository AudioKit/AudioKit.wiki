# RhinoGuitarProcessor

Guitar head and cab simulator.

``` swift
public class RhinoGuitarProcessor: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:preGain:postGain:lowGain:midGain:highGain:distortion:)`

Initialize this Rhino head and cab simulator node

``` swift
public init(_ input: Node, preGain: AUValue = 5.0, postGain: AUValue = 0.7, lowGain: AUValue = 0.0, midGain: AUValue = 0.0, highGain: AUValue = 0.0, distortion: AUValue = 1.0)
```

#### Parameters

  - input: Input node to process
  - preGain: Determines the amount of gain applied to the signal before processing.
  - postGain: Gain applied after processing.
  - lowGain: Amount of Low frequencies.
  - midGain: Amount of Middle frequencies.
  - highGain: Amount of High frequencies.
  - distortion: Distortion Amount

## Properties

### `ComponentDescription`

Unique four-letter identifier "rhgp"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `preGainDef`

Specification details for pre gain

``` swift
let preGainDef
```

### `preGain`

Gain applied before processing.

``` swift
var preGain: AUValue
```

### `postGainDef`

Specification details for post gain

``` swift
let postGainDef
```

### `postGain`

Gain applied after processing.

``` swift
var postGain: AUValue
```

### `lowGainDef`

Specification details for low gain

``` swift
let lowGainDef
```

### `lowGain`

Amount of Low frequencies.

``` swift
var lowGain: AUValue
```

### `midGainDef`

Specification details for mid gain

``` swift
let midGainDef
```

### `midGain`

Amount of Middle frequencies.

``` swift
var midGain: AUValue
```

### `highGainDef`

Specification details for high gain

``` swift
let highGainDef
```

### `highGain`

Amount of High frequencies.

``` swift
var highGain: AUValue
```

### `distortionDef`

Specification details for distortion

``` swift
let distortionDef
```

### `distortion`

Distortion Amount

``` swift
var distortion: AUValue
```
