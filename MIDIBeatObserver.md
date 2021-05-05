# MIDIBeatObserver

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Protocol so that clients may observe beat events

``` swift
public protocol MIDIBeatObserver 
```

</dd>
</dl>

## Default Implementations

### `preparePlay(continue:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when the midi system real time start or continue message arrives.
Will be called when on the very first beat.

``` swift
func preparePlay(continue: Bool) 
```

#### Parameters

  - continue: Whether or not to continue

</dd>
</dl>

### `startFirstBeat(continue:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

First beat of playback after an system real time start or continue message.
This is called on the first clock tick after a start or continue command

``` swift
func startFirstBeat(continue: Bool) 
```

#### Parameters

  - continue: Whether or not to continue

</dd>
</dl>

### `stopSRT()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

system real time stop message

``` swift
func stopSRT() 
```

</dd>
</dl>

### `receivedBeatEvent(beat:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each midi beat event (every 6 midi clock quantums)

``` swift
func receivedBeatEvent(beat: UInt64) 
```

#### Parameters

  - beat: Current beat

</dd>
</dl>

### `receivedQuantum(time:quarterNote:beat:quantum:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each midi clock pulse (quantum = 24 quantums per quarter note)

``` swift
func receivedQuantum(time: MIDITimeStamp, quarterNote: MIDIByte, beat: UInt64, quantum: UInt64) 
```

#### Parameters

  - time: MIDI Time Stamp
  - quarterNote: MIDI Byte
  - beat: Beat as a UInt64
  - quantum: 24 quantums per quarter note

</dd>
</dl>

### `receivedQuarterNoteBeat(quarterNote:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each 24 midi clock pulses

``` swift
func receivedQuarterNoteBeat(quarterNote: MIDIByte) 
```

#### Parameters

  - quarterNote: MIDI Byte

</dd>
</dl>

### `isEqualTo(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equality test

``` swift
func isEqualTo(_ listener: MIDIBeatObserver) -> Bool 
```

#### Parameters

  - listener: Another listener

</dd>
</dl>

## Requirements

### preparePlay(continue:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when the midi system real time start or continue message arrives.
Will be called when on the very first beat.

``` swift
func preparePlay(continue: Bool)
```

#### Parameters

  - continue: Whether or not to continue

</dd>
</dl>

### startFirstBeat(continue:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

First beat of playback after an system real time start or continue message.
This is called on the first clock tick after a start or continue command

``` swift
func startFirstBeat(continue: Bool)
```

#### Parameters

  - continue: Whether or not to continue

</dd>
</dl>

### stopSRT()

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

system real time stop message

``` swift
func stopSRT()
```

</dd>
</dl>

### receivedBeatEvent(beat:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each midi beat event (every 6 midi clock quantums)

``` swift
func receivedBeatEvent(beat: UInt64)
```

#### Parameters

  - beat: Current beat

</dd>
</dl>

### receivedQuantum(time:​quarterNote:​beat:​quantum:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each midi clock pulse (quantum = 24 quantums per quarter note)

``` swift
func receivedQuantum(time: MIDITimeStamp, quarterNote: MIDIByte, beat: UInt64, quantum: UInt64)
```

#### Parameters

  - time: MIDI Time Stamp
  - quarterNote: MIDI Byte
  - beat: Beat as a UInt64
  - quantum: 24 quantums per quarter note

</dd>
</dl>

### receivedQuarterNoteBeat(quarterNote:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each 24 midi clock pulses

``` swift
func receivedQuarterNoteBeat(quarterNote: MIDIByte)
```

#### Parameters

  - quarterNote: MIDI Byte

</dd>
</dl>
