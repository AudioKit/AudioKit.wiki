# VariableDelay.InternalAU

Internal Audio Unit for VariableDelay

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

### `setMaximumTime(_:)`

Set the longest delay time

``` swift
public func setMaximumTime(_ maximumTime: AUValue) 
```

#### Parameters

  - maximumTime: Delay time in seconds
