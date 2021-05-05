# MIDITransformer

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Transformer converting an array of MIDI events into another array

``` swift
public protocol MIDITransformer 
```

</dd>
</dl>

## Default Implementations

### `transform(eventList:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Transform an array of MIDI events into another array

``` swift
func transform(eventList: [MIDIEvent]) -> [MIDIEvent] 
```

#### Parameters

  - eventList: Array of MIDI events

#### Returns

New array of MIDI events

</dd>
</dl>

### `isEqualTo(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equality check

``` swift
func isEqualTo(_ transformer: MIDITransformer) -> Bool 
```

#### Parameters

  - transformer: Another MIDI transformer

#### Returns

True if equal

</dd>
</dl>

## Requirements

### transform(eventList:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Transform an array of MIDI events into another array

``` swift
func transform(eventList: [MIDIEvent]) -> [MIDIEvent]
```

#### Parameters

  - eventList: Array of MIDI events

</dd>
</dl>
