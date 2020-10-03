# MIDITrackView

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Display a MIDI Sequence in a track

``` swift
public class MIDITrackView: UIView
```

</dd>
</dl>

## Inheritance

`UIView`

## Initializers

### `init(frame:midiFile:trackNumber:sampler:sequencer:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Initialize the Track View

``` swift
public convenience init(frame: CGRect, midiFile: URL!, trackNumber: Int, sampler: MIDISampler, sequencer: AppleSequencer)
```

</dd>
</dl>

### `init(frame:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Default init from superclass

``` swift
public override init(frame: CGRect)
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Initialization within Interface Builder

``` swift
public required init?(coder: NSCoder)
```

</dd>
</dl>

## Properties

### `midiTrackNoteMap`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

MIDI Track Note Map

``` swift
var midiTrackNoteMap: MIDIFileTrackNoteMap!
```

</dd>
</dl>

### `sampler`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Sampler

``` swift
var sampler: MIDISampler!
```

</dd>
</dl>

### `sequencer`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Sequencer

``` swift
var sequencer: AppleSequencer!
```

</dd>
</dl>

### `noteZoomConstant`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

How far the view is zoomed in

``` swift
var noteZoomConstant: Double = 10_000.0
```

</dd>
</dl>

## Methods

### `play()`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Cursor which displays for the first few seconds of the midi clip until it goes out of bounds

``` swift
public func play()
```

</dd>
</dl>

### `stop()`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Stop

``` swift
public func stop()
```

</dd>
</dl>

### `populateViewNotes()`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Populate view notes

``` swift
public func populateViewNotes()
```

</dd>
</dl>
