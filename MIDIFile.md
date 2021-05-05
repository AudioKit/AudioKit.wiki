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
public var filename: String
```

</dd>
</dl>

### `trackChunks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of track chunks

``` swift
public var trackChunks: [MIDIFileTrackChunk] 
```

</dd>
</dl>

### `tempoTrack`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Optional tempo track

``` swift
public var tempoTrack: MIDIFileTempoTrack? 
```

</dd>
</dl>

### `tracks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of MIDI File tracks

``` swift
public var tracks: [MIDIFileTrack] 
```

</dd>
</dl>

### `format`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Format integer

``` swift
public var format: Int 
```

</dd>
</dl>

### `numberOfTracks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Track count

``` swift
public var numberOfTracks: Int 
```

</dd>
</dl>

### `timeFormat`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Time format

``` swift
public var timeFormat: MIDITimeFormat? 
```

</dd>
</dl>

### `ticksPerBeat`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of ticks per beat

``` swift
public var ticksPerBeat: Int? 
```

</dd>
</dl>

### `framesPerSecond`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of frames per second

``` swift
public var framesPerSecond: Int? 
```

</dd>
</dl>

### `ticksPerFrame`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Number of ticks per frame

``` swift
public var ticksPerFrame: Int? 
```

</dd>
</dl>

### `timeDivision`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Time division to use

``` swift
public var timeDivision: UInt16 
```

</dd>
</dl>
