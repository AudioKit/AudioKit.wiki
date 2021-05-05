# Shaker.InternalAU

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unti for shaker

``` swift
public class InternalAU: AudioUnitBase 
```

</dd>
</dl>

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `createDSP()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create shaker DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

</dd>
</dl>

### `trigger(type:amplitude:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Trigger the shaker

``` swift
public func trigger(type: AUValue, amplitude: AUValue) 
```

#### Parameters

  - type: Type of shaker to create
  - amplitude: How hard to shake or velocity

</dd>
</dl>
