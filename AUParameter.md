# Extensions on AUParameter

## Initializers

### `init(identifier:name:address:range:unit:flags:)`

Initialize with all specification

``` swift
@nonobjc
    convenience init(identifier: String,
                     name: String,
                     address: AUParameterAddress,
                     range: ClosedRange<AUValue>,
                     unit: AudioUnitParameterUnit,
                     flags: AudioUnitParameterOptions) 
```

#### Parameters

  - identifier: ID String
  - name: Unique name
  - address: Parameter address
  - range: Range of valid values
  - unit: Physical units
  - flags: Parameter options
