# MIDIPlayer

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Simple MIDI Player based on Apple's AVAudioSequencer which has limited capabilities

``` swift
public class MIDIPlayer: AVAudioSequencer 
```

</dd>
</dl>

## Inheritance

`AVAudioSequencer`, `Collection`

## Nested Type Aliases

### `Element`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

This is a collection of AVMusicTracks, so we define element as such

``` swift
public typealias Element = AVMusicTrack
```

</dd>
</dl>

### `Index`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Index by an integer

``` swift
public typealias Index = Int
```

</dd>
</dl>

## Initializers

### `init(audioEngine:filename:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the sequence with a MIDI file

``` swift
public init(audioEngine: AVAudioEngine, filename: String) 
```

#### Parameters

  - filename: Location of the MIDI File
  - audioEngine: AVAudioEngine to associate with

</dd>
</dl>

## Properties

### `startIndex`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start Index

``` swift
public var startIndex: Index 
```

</dd>
</dl>

### `endIndex`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Ending index

``` swift
public var endIndex: Index 
```

</dd>
</dl>

### `tempo`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Tempo in beats per minute

``` swift
public var tempo: Double = 120.0
```

</dd>
</dl>

### `loopEnabled`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Loop control

``` swift
public var loopEnabled: Bool = false
```

</dd>
</dl>

### `length`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Length of longest track in the sequence

``` swift
public var length: Duration 
```

</dd>
</dl>

### `currentPosition`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Current Time

``` swift
public var currentPosition: Duration 
```

</dd>
</dl>

### `currentRelativePosition`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Current Time relative to sequencer length

``` swift
public var currentRelativePosition: Duration 
```

</dd>
</dl>

## Methods

### `index(after:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Next index

``` swift
public func index(after index: Index) -> Index 
```

#### Parameters

  - index: Current Index

#### Returns

Next index

</dd>
</dl>

### `rewind()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Rewind the sequence

``` swift
public func rewind() 
```

</dd>
</dl>

### `sequence(from:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Load a sequence from data

``` swift
public func sequence(from data: Data) 
```

#### Parameters

  - data: data to create sequence from

</dd>
</dl>

### `toggleLoop()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Set loop functionality of entire sequence

``` swift
public func toggleLoop() 
```

</dd>
</dl>

### `enableLooping()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Enable looping for all tracks - loops entire sequence

``` swift
public func enableLooping() 
```

</dd>
</dl>

### `enableLooping(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Enable looping for all tracks with specified length

``` swift
public func enableLooping(_ loopLength: Duration) 
```

#### Parameters

  - loopLength: Loop length in beats

</dd>
</dl>

### `disableLooping()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Disable looping for all tracks

``` swift
public func disableLooping() 
```

</dd>
</dl>

### `play()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Play the sequence

``` swift
public func play() 
```

</dd>
</dl>

### `setGlobalAVAudioUnitOutput(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Set the Audio Unit output for all tracks - on hold while technology is still unstable

``` swift
public func setGlobalAVAudioUnitOutput(_ audioUnit: AVAudioUnit) 
```

</dd>
</dl>

### `loadMIDIFile(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Load a MIDI file

``` swift
public func loadMIDIFile(_ filename: String) 
```

#### Parameters

  - filename: MIDI FIle name

</dd>
</dl>

### `setGlobalMIDIOutput(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Set the midi output for all tracks

``` swift
public func setGlobalMIDIOutput(_ midiEndpoint: MIDIEndpointRef) 
```

#### Parameters

  - midiEndpoint: MIDI Endpoint

</dd>
</dl>
