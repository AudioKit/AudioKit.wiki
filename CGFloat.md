# Extensions on CGFloat

## Methods

### `mapped(from:to:)`

Map the value to a new range
Return a value on \[from.lowerBound,from.upperBound\] to a \[to.lowerBound, to.upperBound\] range

``` swift
public func mapped(from source: ClosedRange<CGFloat> = 0...1.0, to target: ClosedRange<CGFloat> = 0...1.0) -> CGFloat 
```

#### Parameters

  - from source: Current range (Default: 0...1.0)
  - to target: Desired range (Default: 0...1.0)

### `mappedInverted(from:to:)`

Map the value to a new inverted range
Return a value on \[from.lowerBound,from.upperBound\] to the inverse of a \[to.lowerBound, to.upperBound\] range

``` swift
public func mappedInverted(from source: ClosedRange<CGFloat> = 0...1.0, to target: ClosedRange<CGFloat> = 0...1.0) -> CGFloat 
```

#### Parameters

  - from source: Current range (Default: 0...1.0)
  - to target: Desired range (Default: 0...1.0)

### `mappedLog10(from:to:)`

Map the value to a new range at a base-10 logarithmic scaling
Return a value on \[from.lowerBound,from.upperBound\] to a \[to.lowerBound, to.upperBound\] range

``` swift
public func mappedLog10(from source: ClosedRange<CGFloat> = 0...1.0, to target: ClosedRange<CGFloat> = 0...1.0) -> CGFloat 
```

#### Parameters

  - from source: Current range (Default: 0...1.0)
  - to target: Desired range (Default: 0...1.0)

### `mappedExp(from:to:)`

Map the value to a new range at a base e^log(n) scaling
Return a value on \[from.lowerBound,from.upperBound\] to a \[to.lowerBound, to.upperBound\] range

``` swift
public func mappedExp(from source: ClosedRange<CGFloat> = 0...1.0, to target: ClosedRange<CGFloat> = 0...1.0) -> CGFloat 
```

#### Parameters

  - from source: Current range (Default: 0...1.0)
  - to target: Desired range (Default: 0...1.0)
