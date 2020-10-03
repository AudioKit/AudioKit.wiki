# FormantFilter

When fed with a pulse train, it will generate a series of overlapping grains.
Overlapping will occur when 1/freq \< dec, but there is no upper limit on the number of overlaps.

``` swift
public class FormantFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:centerFrequency:attackDuration:decayDuration:)`

Initialize this filter node

``` swift
public init(_ input: Node, centerFrequency: AUValue = 1_000, attackDuration: AUValue = 0.007, decayDuration: AUValue = 0.04)
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency.
  - attackDuration: Impulse response attack time (in seconds).
  - decayDuration: Impulse reponse decay time (in seconds)

## Properties

### `ComponentDescription`

Unique four-letter identifier "fofi"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
let centerFrequencyDef
```

### `centerFrequency`

Center frequency.

``` swift
var centerFrequency: AUValue
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
let attackDurationDef
```

### `attackDuration`

Impulse response attack time (in seconds).

``` swift
var attackDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
let decayDurationDef
```

### `decayDuration`

Impulse reponse decay time (in seconds)

``` swift
var decayDuration: AUValue
```
