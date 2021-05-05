# FlatFrequencyResponseReverb.InternalAU

Internal Audio Unit for FlatFrequencyResponseReverb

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

### `setLoopDuration(_:)`

Set loop duration

``` swift
public func setLoopDuration(_ duration: AUValue) 
```

#### Parameters

  - duration: Duration in seconds
