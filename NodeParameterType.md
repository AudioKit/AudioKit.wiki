# NodeParameterType

Base protocol for any type supported by @Parameter

``` swift
public protocol NodeParameterType 
```

## Requirements

### toAUValue()

Get the float value

``` swift
func toAUValue() -> AUValue
```

### init(\_:​)

Initialize with a floating point number

``` swift
init(_ value: AUValue)
```

#### Parameters

  - value: initial value
