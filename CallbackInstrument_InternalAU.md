# CallbackInstrument.InternalAU

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit for callback instrument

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

Create the DSP Refence for this node

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

</dd>
</dl>

### `setCallback(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Set callback for the instrument

``` swift
public func setCallback(_ callback: MIDICallback?) 
```

#### Parameters

  - callback: MIDI Callback

</dd>
</dl>
