# Parameter

Wraps NodeParameter so we can easily assign values to it.

``` swift
@propertyWrapper
public struct Parameter<Value: NodeParameterType>: ParameterBase 
```

Instead of`osc.frequency.value = 440`, we have `osc.frequency = 440`

Use the $ operator to access the underlying NodeParameter. For example:
`osc.$frequency.maxValue`

When writing an Node, use:

``` 
@Parameter var myParameterName: AUValue
```

This syntax gives us additional flexibility for how parameters are implemented internally.

Note that we don't allow initialization of Parameters to values
because we don't yet have an underlying AUParameter.

## Inheritance

[`ParameterBase`](./ParameterBase)

## Initializers

### `init()`

Empty initializer

``` swift
public init() 
```

## Properties

### `wrappedValue`

Get the wrapped value

``` swift
public var wrappedValue: Value 
```

### `projectedValue`

Get the projected value

``` swift
public var projectedValue: NodeParameter 
```
