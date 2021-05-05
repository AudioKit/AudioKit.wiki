# TransientShaper.InternalAU

Internal audio unit for Transient Shaper

``` swift
public class InternalAU: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `getParameterDefs()`

Get an array of the parameter definitions

``` swift
public override func getParameterDefs() -> [NodeParameterDef]? 
```

#### Returns

Array of parameter definitions

### `createDSP()`

Create the DSP Reference for this node

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference
