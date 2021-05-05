# HighShelfParametricEqualizerFilter.InternalAU

Internal Audio Unit for HighShelfParametricEqualizerFilter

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
