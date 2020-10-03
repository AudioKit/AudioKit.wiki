# MetalBar

Physical model approximating the sound of a struck metal bar
TODO This node needs to have tests

``` swift
public class MetalBar: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(leftBoundaryCondition:rightBoundaryCondition:decayDuration:scanSpeed:position:strikeVelocity:strikeWidth:stiffness:highFrequencyDamping:)`

Initialize this Bar node

``` swift
public init(leftBoundaryCondition: AUValue = 1, rightBoundaryCondition: AUValue = 1, decayDuration: AUValue = 3, scanSpeed: AUValue = 0.25, position: AUValue = 0.2, strikeVelocity: AUValue = 500, strikeWidth: AUValue = 0.05, stiffness: AUValue = 3, highFrequencyDamping: AUValue = 0.001)
```

#### Parameters

  - leftBoundaryCondition: Boundary condition at left end of bar. 1 = clamped, 2 = pivoting, 3 = free
  - rightBoundaryCondition: Boundary condition at right end of bar. 1 = clamped, 2 = pivoting, 3 = free
  - decayDuration: 30db decay time (in seconds).
  - scanSpeed: Speed of scanning the output location.
  - position: Position along bar that strike occurs.
  - strikeVelocity: Normalized strike velocity
  - strikeWidth: Spatial width of strike.
  - stiffness: Dimensionless stiffness parameter
  - highFrequencyDamping: High-frequency loss parameter. Keep this small

## Properties

### `ComponentDescription`

Unique four-letter identifier "mbar"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `leftBoundaryConditionDef`

Specification details for leftBoundaryCondition

``` swift
let leftBoundaryConditionDef
```

### `leftBoundaryCondition`

Boundary condition at left end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
var leftBoundaryCondition: AUValue
```

### `rightBoundaryConditionDef`

Specification details for rightBoundaryCondition

``` swift
let rightBoundaryConditionDef
```

### `rightBoundaryCondition`

Boundary condition at right end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
var rightBoundaryCondition: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
let decayDurationDef
```

### `decayDuration`

30db decay time (in seconds).

``` swift
var decayDuration: AUValue
```

### `scanSpeedDef`

Specification details for scanSpeed

``` swift
let scanSpeedDef
```

### `scanSpeed`

Speed of scanning the output location.

``` swift
var scanSpeed: AUValue
```

### `positionDef`

Specification details for position

``` swift
let positionDef
```

### `position`

Position along bar that strike occurs.

``` swift
var position: AUValue
```

### `strikeVelocityDef`

Specification details for strikeVelocity

``` swift
let strikeVelocityDef
```

### `strikeVelocity`

Normalized strike velocity

``` swift
var strikeVelocity: AUValue
```

### `strikeWidthDef`

Specification details for strikeWidth

``` swift
let strikeWidthDef
```

### `strikeWidth`

Spatial width of strike.

``` swift
var strikeWidth: AUValue
```

## Methods

### `trigger()`

Trigger the sound with current parameters

``` swift
open func trigger()
```
