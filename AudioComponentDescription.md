# Extensions on AudioComponentDescription

## Initializers

### `init(type:subType:)`

Initialize with type and sub-type

``` swift
public init(type: OSType, subType: OSType) 
```

#### Parameters

  - type: Primary type
  - subType: OSType Subtype

### `init(appleEffect:)`

Initialize with an Apple effect

``` swift
public init(appleEffect subType: OSType) 
```

#### Parameters

  - subType: Apple effect subtype

### `init(effect:)`

Initialize as an effect with sub-type

``` swift
public init(effect subType: OSType) 
```

#### Parameters

  - subType: OSType

### `init(effect:)`

Initialize as an effect with sub-type string

``` swift
public init(effect subType: String) 
```

#### Parameters

  - subType: Subtype string

### `init(mixer:)`

Initialize as a mixer with a sub-type string

``` swift
public init(mixer subType: String) 
```

#### Parameters

  - subType: Subtype string

### `init(generator:)`

Initialize as a generator with a sub-type string

``` swift
public init(generator subType: String) 
```

#### Parameters

  - subType: Subtype string

### `init(instrument:)`

Initialize as an instrument with a sub-type string

``` swift
public init(instrument subType: String) 
```

#### Parameters

  - subType: Subtype string
