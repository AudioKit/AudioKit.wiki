# MIDISampler

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI receiving Sampler

``` swift
open class MIDISampler: AppleSampler, NamedNode 
```

Be sure to enableMIDI if you want to receive messages

</dd>
</dl>

## Inheritance

[`AppleSampler`](./AppleSampler), [`NamedNode`](./NamedNode)

## Initializers

### `init(name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI Sampler

``` swift
public init(name midiOutputName: String? = nil) 
```

#### Parameters

  - midiOutputName: Name of the instrument's MIDI output

</dd>
</dl>

## Properties

### `midiIn`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Input

``` swift
open var midiIn 
```

</dd>
</dl>

### `name`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Name of the instrument

``` swift
open var name = "(unset)"
```

</dd>
</dl>

## Methods

### `enableMIDI(_:name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Enable MIDI input from a given MIDI client
This is not in the init function because it must be called AFTER you start AudioKit

``` swift
public func enableMIDI(_ midiClient: MIDIClientRef = MIDI.sharedInstance.client,
                           name: String? = nil) 
```

#### Parameters

  - midiClient: A reference to the MIDI client
  - name: Name to connect with

</dd>
</dl>

### `receivedMIDINoteOn(noteNumber:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI commands that come in externally

``` swift
public func receivedMIDINoteOn(noteNumber: MIDINoteNumber,
                                   velocity: MIDIVelocity,
                                   channel: MIDIChannel) throws 
```

#### Parameters

  - noteNumber: MIDI Note number
  - velocity: MIDI velocity
  - channel: MIDI channel

</dd>
</dl>

### `midiCC(_:value:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle MIDI CC that come in externally

``` swift
public func midiCC(_ controller: MIDIByte, value: MIDIByte, channel: MIDIChannel) 
```

#### Parameters

  - controller: MIDI CC number
  - value: MIDI CC value
  - channel: MIDI CC channel

</dd>
</dl>

### `play(noteNumber:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start a note or trigger a sample

``` swift
open override func play(noteNumber: MIDINoteNumber,
                            velocity: MIDIVelocity,
                            channel: MIDIChannel) 
```

NB: when using an audio file, noteNumber 60 will play back the file at normal
speed, 72 will play back at double speed (1 octave higher), 48 will play back at
half speed (1 octave lower) and so on

#### Parameters

  - noteNumber: MIDI note number
  - velocity: MIDI velocity
  - channel: MIDI channel

</dd>
</dl>

### `stop(noteNumber:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop a note

``` swift
open override func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel) 
```

</dd>
</dl>

### `destroyEndpoint()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Discard all virtual ports

``` swift
public func destroyEndpoint() 
```

</dd>
</dl>
