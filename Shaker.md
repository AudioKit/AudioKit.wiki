# Shaker

STK Shaker

``` swift
public class Shaker: STKBase 
```

## Inheritance

[`STKBase`](./STKBase)

## Initializers

### `init()`

Initialize the physical model

``` swift
public init() 
```

## Methods

### `trigger(type:amplitude:)`

Trigger the sound with a set of parameters

``` swift
public func trigger(type: ShakerType, amplitude: Double = 0.5) 
```

#### Parameters

  - type: various shaker types are supported
  - amplitude: how hard to shake
