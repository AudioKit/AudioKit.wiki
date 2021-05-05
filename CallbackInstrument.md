# CallbackInstrument

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

New sample-accurate version of CallbackInstrument
Old CallbackInstrument renamed to MIDICallbackInstrument
If you have used this before, you should be able to simply switch to MIDICallbackInstrument

``` swift
open class CallbackInstrument: PolyphonicNode, AudioUnitContainer 
```

</dd>
</dl>

## Inheritance

[`PolyphonicNode`](./PolyphonicNode), [`AudioUnitContainer`](./AudioUnitContainer)

## Nested Type Aliases

### `AudioUnitType`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit type

``` swift
public typealias AudioUnitType = InternalAU
```

</dd>
</dl>

## Initializers

### `init(midiCallback:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the callback instrument

``` swift
public init(midiCallback: MIDICallback? = nil) 
```

#### Parameters

  - midiCallback: Optional MIDI Callback

</dd>
</dl>

## Properties

### `ComponentDescription`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Four letter unique description "clbk"

``` swift
public static let ComponentDescription 
```

</dd>
</dl>

### `internalAU`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

</dd>
</dl>
