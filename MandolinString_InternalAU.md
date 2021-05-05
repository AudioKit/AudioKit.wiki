# MandolinString.InternalAU

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit for mandolin string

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

Create mandolin string DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP reference

</dd>
</dl>

### `trigger(note:velocity:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Trigger a mandolin string note

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity) 
```

#### Parameters

  - note: MIDI Note Number
  - velocity: MIDI Velocity

</dd>
</dl>
