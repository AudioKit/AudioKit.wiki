# MIDIFileTempoTrack

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI File Tempo Track

``` swift
public struct MIDIFileTempoTrack
```

</dd>
</dl>

## Properties

### `track`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Associated MIDI File Track

``` swift
let track: MIDIFileTrack
```

</dd>
</dl>

### `length`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Length of MIDI File tempo track

``` swift
var length: Double
```

</dd>
</dl>

### `name`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Track name

``` swift
var name: String?
```

</dd>
</dl>

### `events`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of events included on the track

``` swift
var events: [MIDIEvent]
```

</dd>
</dl>

### `metaEvents`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Custom MIDI meta events contained on the track

``` swift
var metaEvents: [MIDICustomMetaEvent]
```

</dd>
</dl>

### `tempoData`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of tempo byts

``` swift
var tempoData
```

</dd>
</dl>

### `tempo`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Current tempo

``` swift
var tempo: Float
```

</dd>
</dl>
