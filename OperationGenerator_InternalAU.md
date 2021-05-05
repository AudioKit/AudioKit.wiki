# OperationGenerator.InternalAU

Internal audio unit for Operation Generator

``` swift
public class InternalAU: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `getParameterDefs()`

Get an array of the parameter definitions

``` swift
public override func getParameterDefs() -> [NodeParameterDef] 
```

#### Returns

Array of parameter definitions

### `createDSP()`

Create the DSP Refence for this node

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

### `trigger()`

Trigger the operation generator

``` swift
public override func trigger() 
```

### `setSporth(_:)`

Set sporth string

``` swift
public func setSporth(_ sporth: String) 
```

#### Parameters

  - sporth: Sporth string
