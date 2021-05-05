# Extensions on Double

## Methods

### `value()`

Get basic value as a double

``` swift
public func value() -> Double 
```

### `mapped(from:to:)`

Map the value to a new range
Return a value on \[from.lowerBound,from.upperBound\] to a \[to.lowerBound, to.upperBound\] range

``` swift
public func mapped(from source: ClosedRange<Double> = 0...1.0, to target: ClosedRange<Double> = 0...1.0) -> Double 
```

#### Parameters

  - from source: Current range (Default: 0...1.0)
  - to target: Desired range (Default: 0...1.0)
