# MIDIFileTrackNoteMap

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Get the MIDI events which occur inside a MIDI track in a MIDI file

``` swift
public class MIDIFileTrackNoteMap 
```

</dd>
</dl>

## Initializers

### `init(midiFile:trackNumber:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize track map

``` swift
public init(midiFile: MIDIFile, trackNumber: Int) 
```

#### Parameters

  - midiFile: MIDI File
  - trackNumber: Track Number

</dd>
</dl>

## Properties

### `midiTrack`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI File Track

``` swift
public let midiTrack: MIDIFileTrack!
```

</dd>
</dl>

### `midiFile`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI File

``` swift
public let midiFile: MIDIFile!
```

</dd>
</dl>

### `trackNumber`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Track number

``` swift
public let trackNumber: Int!
```

</dd>
</dl>

### `loNote`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Low Note

``` swift
public var loNote: Int 
```

</dd>
</dl>

### `hiNote`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

High note

``` swift
public var hiNote: Int 
```

</dd>
</dl>

### `noteRange`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Note Range

``` swift
public var noteRange: Int 
```

</dd>
</dl>

### `endOfTrack`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

End of track

``` swift
public var endOfTrack: Double 
```

</dd>
</dl>

### `noteList`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A list of all the note events in the MIDI file for tracking purposes

``` swift
public var noteList: [MIDINoteDuration] 
```

</dd>
</dl>
