# Convolution.InternalAU

Internal audio unit for convolution

``` swift
public class InternalAU: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `createDSP()`

Create the DSP Refence for this node

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

### `setPartitionLength(_:)`

Set Partition Length

``` swift
public func setPartitionLength(_ length: Int) 
```

#### Parameters

  - length: Length of partition
