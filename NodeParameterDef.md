# NodeParameterDef

Definition or specification of a node parameter

``` swift
public struct NodeParameterDef 
```

## Initializers

### `init(identifier:name:address:defaultValue:range:unit:flags:)`

Initialize node parameter definition with all data

``` swift
public init(identifier: String,
                name: String,
                address: AUParameterAddress,
                defaultValue: AUValue,
                range: ClosedRange<AUValue>,
                unit: AudioUnitParameterUnit,
                flags: AudioUnitParameterOptions = .default) 
```

#### Parameters

  - identifier: Unique ID
  - name: Name
  - address: Address
  - defaultValue: Starting value
  - range: Value range
  - unit: Physical units
  - flags: Audio Unit Parameter options

## Properties

### `identifier`

Unique ID

``` swift
public var identifier: String
```

### `name`

Name

``` swift
public var name: String
```

### `address`

Address

``` swift
public var address: AUParameterAddress
```

### `defaultValue`

Starting value if not set in initializer

``` swift
public var defaultValue: AUValue = 0.0
```

### `range`

Value Range

``` swift
public var range: ClosedRange<AUValue>
```

### `unit`

Physical Units

``` swift
public var unit: AudioUnitParameterUnit
```

### `flags`

Options

``` swift
public var flags: AudioUnitParameterOptions
```
