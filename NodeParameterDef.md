# NodeParameterDef

Definition or specification of a node parameter

``` swift
public struct NodeParameterDef
```

## Initializers

### `init(identifier:name:address:range:unit:flags:)`

Initialize node parameter definition with all data

``` swift
public init(identifier: String, name: String, address: AUParameterAddress, range: ClosedRange<AUValue>, unit: AudioUnitParameterUnit, flags: AudioUnitParameterOptions)
```

#### Parameters

  - identifier: Unique ID
  - name: Name
  - address: Address
  - range: Value range
  - unit: Physical units
  - flags: \<\#flags description\#\>Options

## Properties

### `identifier`

Unique ID

``` swift
var identifier: String
```

### `name`

Name

``` swift
var name: String
```

### `address`

Address

``` swift
var address: AUParameterAddress
```

### `range`

Value Range

``` swift
var range: ClosedRange<AUValue>
```

### `unit`

Physical Units

``` swift
var unit: AudioUnitParameterUnit
```

### `flags`

Options

``` swift
var flags: AudioUnitParameterOptions
```
