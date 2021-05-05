# DiodeClipper.InternalAU

Internal audio unit for diode clipper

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

Create diode clipper DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference
