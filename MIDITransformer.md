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
