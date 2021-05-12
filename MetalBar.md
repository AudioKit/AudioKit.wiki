# MetalBar

Physical model approximating the sound of a struck metal bar

``` swift
public class MetalBar: Node, Triggerable 
```

## Inheritance

[`Triggerable`](./Triggerable), [`Node`](./Node)

## Initializers

### `init(leftBoundaryCondition:rightBoundaryCondition:decayDuration:scanSpeed:position:strikeVelocity:strikeWidth:stiffness:highFrequencyDamping:)`

Initialize this Bar node

``` swift
public init(
        leftBoundaryCondition: AUValue = leftBoundaryConditionDef.defaultValue,
        rightBoundaryCondition: AUValue = rightBoundaryConditionDef.defaultValue,
        decayDuration: AUValue = decayDurationDef.defaultValue,
        scanSpeed: AUValue = scanSpeedDef.defaultValue,
        position: AUValue = positionDef.defaultValue,
        strikeVelocity: AUValue = strikeVelocityDef.defaultValue,
        strikeWidth: AUValue = strikeWidthDef.defaultValue,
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

### `leftBoundaryConditionDef`

Specification details for leftBoundaryCondition

``` swift
public static let leftBoundaryConditionDef 
```

### `leftBoundaryCondition`

Boundary condition at left end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
@Parameter(leftBoundaryConditionDef) public var leftBoundaryCondition: AUValue
```

### `rightBoundaryConditionDef`

Specification details for rightBoundaryCondition

``` swift
public static let rightBoundaryConditionDef 
```

### `rightBoundaryCondition`

Boundary condition at right end of bar. 1 = clamped, 2 = pivoting, 3 = free

``` swift
@Parameter(rightBoundaryConditionDef) public var rightBoundaryCondition: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

30db decay time (in seconds).

``` swift
@Parameter(decayDurationDef) public var decayDuration: AUValue
```

### `scanSpeedDef`

Specification details for scanSpeed

``` swift
public static let scanSpeedDef 
```

### `scanSpeed`

Speed of scanning the output location.

``` swift
@Parameter(scanSpeedDef) public var scanSpeed: AUValue
```

### `positionDef`

Specification details for position

``` swift
public static let positionDef 
```

### `position`

Position along bar that strike occurs.

``` swift
@Parameter(positionDef) public var position: AUValue
```

### `strikeVelocityDef`

Specification details for strikeVelocity

``` swift
public static let strikeVelocityDef 
```

### `strikeVelocity`

Normalized strike velocity

``` swift
@Parameter(strikeVelocityDef) public var strikeVelocity: AUValue
```

### `strikeWidthDef`

Specification details for strikeWidth

``` swift
public static let strikeWidthDef 
```

### `strikeWidth`

Spatial width of strike.

``` swift
@Parameter(strikeWidthDef) public var strikeWidth: AUValue
```
