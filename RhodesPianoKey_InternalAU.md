# RhodesPianoKey.InternalAU

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit for Rhodes piano key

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

Create Rhodes Piano Key DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

</dd>
</dl>

### `trigger(note:velocity:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Trigger a rhoes piano key note

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity) 
```

#### Parameters

  - note: MIDI Note Number
  - velocity: MIDI Velocity

</dd>
</dl>
