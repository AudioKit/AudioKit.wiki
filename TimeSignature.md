# TimeSignature

Time Signature

``` swift
public struct TimeSignature: CustomStringConvertible, Equatable 
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init(topValue:bottomValue:)`

Initialize the time signature

``` swift
public init(topValue: UInt8 = 4, bottomValue: TimeSignatureBottomValue = .four) 
```

#### Parameters

  - topValue: Numerator
  - bottomValue: Denominator

## Properties

### `topValue`

Numerator of the time signature

``` swift
public var topValue: UInt8 = 4
```

### `bottomValue`

Denominator of the time signature

``` swift
public var bottomValue: TimeSignatureBottomValue = .four
```

### `readableTimeSignature`

Time signature tuple

``` swift
public var readableTimeSignature: (Int, Int) 
```

### `description`

Pretty printout

``` swift
public var description: String 
```
