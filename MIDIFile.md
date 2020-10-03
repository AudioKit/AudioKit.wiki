# MIDIFile

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI File

``` swift
public struct MIDIFile
```

</dd>
</dl>

## Initializers

### `init(url:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize with a URL

``` swift
public init(url: URL)
```

#### Parameters

  - url: URL to MIDI File

</dd>
</dl>

### `init(path:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize with a path

``` swift
public init(path: String)
```

#### Parameters

  - path: Path to MIDI FIle

</dd>
</dl>

## Properties

### `filename`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

File name

``` swift
var filename: String
```

</dd>
</dl>

### `trackChunks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of track chunks

``` swift
var trackChunks: [MIDIFileTrackChunk]
```

</dd>
</dl>

### `tempoTrack`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Optional tempo track

``` swift
var tempoTrack: MIDIFileTempoTrack?
```

</dd>
</dl>

### `tracks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of MIDI File tracks

``` swift
var tracks: [MIDIFileTrack]
```

</dd>
</dl>

### `format`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Format integer

``` swift
var format: Int
```

</dd>
</dl>

### `numberOfTracks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Track count

``` swift
var numberOfTracks: Int
```

</dd>
</dl>

### `timeFormat`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Time format

``` swift
var timeFormat: MIDITimeFormat?
```

</dd>
</dl>

### `ticksPerBeat`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of ticks per beat

``` swift
var ticksPerBeat: Int?
```

</dd>
</dl>

### `framesPerSecond`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of frames per second

``` swift
var framesPerSecond: Int?
```

</dd>
</dl>

### `ticksPerFrame`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of ticks per frame

``` swift
var ticksPerFrame: Int?
```

</dd>
</dl>

### `timeDivision`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Time division to use

``` swift
var timeDivision: UInt16
```

</dd>
</dl>
