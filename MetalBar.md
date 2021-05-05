# MetalBar

Physical model approximating the sound of a struck metal bar

``` swift
public class MetalBar: Node, AudioUnitContainer, Toggleable 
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

### `init(leftBoundaryCondition:rightBoundaryCondition:decayDuration:scanSpeed:position:strikeVelocity:strikeWidth:stiffness:highFrequencyDamping:)`

Initialize this Bar node

``` swift
public init(
        leftBoundaryCondition: AUValue = 1,
        rightBoundaryCondition: AUValue = 1,
        decayDuration: AUValue = 3,
        scanSpeed: AUValue = 0.25,
        position: AUValue = 0.2,
        strikeVelocity: AUValue = 500,
        strikeWidth: AUValue = 0.05,
        stiffness: AUValue = 3,
        highFrequencyDamping: AUValue = 0.001
    ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `leftBoundaryConditionDef`

Specification details for leftBoundaryCondition

``` swift
public static let leftBoundaryConditionDef 
```

### `leftBoundaryCondition`

Boundary condition at left end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
@Parameter public var leftBoundaryCondition: AUValue
```

### `rightBoundaryConditionDef`

Specification details for rightBoundaryCondition

``` swift
public static let rightBoundaryConditionDef 
```

### `rightBoundaryCondition`

Boundary condition at right end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
@Parameter public var rightBoundaryCondition: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

30db decay time (in seconds).

``` swift
@Parameter public var decayDuration: AUValue
```

### `scanSpeedDef`

Specification details for scanSpeed

``` swift
public static let scanSpeedDef 
```

### `scanSpeed`

Speed of scanning the output location.

``` swift
@Parameter public var scanSpeed: AUValue
```

### `positionDef`

Specification details for position

``` swift
public static let positionDef 
```

### `position`

Position along bar that strike occurs.

``` swift
@Parameter public var position: AUValue
```

### `strikeVelocityDef`

Specification details for strikeVelocity

``` swift
public static let strikeVelocityDef 
```

### `strikeVelocity`

Normalized strike velocity

``` swift
@Parameter public var strikeVelocity: AUValue
```

### `strikeWidthDef`

Specification details for strikeWidth

``` swift
public static let strikeWidthDef 
```

### `strikeWidth`

Spatial width of strike.

``` swift
@Parameter public var strikeWidth: AUValue
```

## Methods

### `trigger()`

Trigger the sound with current parameters

``` swift
open func trigger() 
```
