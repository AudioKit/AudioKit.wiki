# TubularBells

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

STK TubularBells

``` swift
public class TubularBells: Node, AudioUnitContainer, Tappable, Toggleable
```

</dd>
</dl>

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

</dd>
</dl>

## Initializers

### `init()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the STK Tubular Bells model

``` swift
public init()
```

#### Parameters

  - note: MIDI note number
  - velocity: Amplitude or volume expressed as a MIDI Velocity 0-127

</dd>
</dl>

## Properties

### `ComponentDescription`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Unique four-letter identifier "tbel"

``` swift
let ComponentDescription
```

</dd>
</dl>

### `internalAU`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit type

``` swift
var internalAU: AudioUnitType?
```

</dd>
</dl>

## Methods

### `trigger(note:velocity:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Trigger the sound with a set of parameters

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity = 127)
```

#### Parameters

  - note: MIDI note number
  - velocity: Amplitude or volume expressed as a MIDI Velocity 0-127

</dd>
</dl>
