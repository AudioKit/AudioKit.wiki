# DynamicOscillator.InternalAU

Internal Audio Unit for DynamicOscillator

``` swift
public class InternalAU: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `getParameterDefs()`

Get an array of the parameter definitions

``` swift
override public func getParameterDefs() -> [NodeParameterDef] 
```

#### Returns

Array of parameter definitions

### `createDSP()`

Create the DSP Refence for this node

``` swift
override public func createDSP() -> DSPRef 
```

#### Returns

DSP Reference (Pointer to an instance of an DSPBase subclass)
