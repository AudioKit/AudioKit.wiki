# MIDITempoObserver

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Tempo Observer

``` swift
public protocol MIDITempoObserver 
```

</dd>
</dl>

## Default Implementations

### `midiClockLeaderMode()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when a clock slave mode is entered and this client is not allowed to become a clock master
This signifies that there is an incoming midi clock detected

``` swift
func midiClockLeaderMode() 
```

</dd>
</dl>

### `midiClockLeaderEnabled()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when this client is allowed to become a clock master

``` swift
func midiClockLeaderEnabled() 
```

</dd>
</dl>

### `receivedTempo(bpm:label:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each time the BPM is updated from the midi clock

``` swift
func receivedTempo(bpm: BPMType, label: String) 
```

#### Parameters

  - bpm: Beats Per Minute

</dd>
</dl>

### `isEqualTo(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equality test

``` swift
func isEqualTo(_ listener: MIDITempoObserver) -> Bool 
```

#### Parameters

  - listener: Another listener

</dd>
</dl>

## Requirements

### midiClockLeaderMode()

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when a clock slave mode is entered and this client is not allowed to become a clock master
This signifies that there is an incoming midi clock detected

``` swift
func midiClockLeaderMode()
```

</dd>
</dl>

### midiClockLeaderEnabled()

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when this client is allowed to become a clock master

``` swift
func midiClockLeaderEnabled()
```

</dd>
</dl>

### receivedTempo(bpm:​label:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called each time the BPM is updated from the midi clock

``` swift
func receivedTempo(bpm: BPMType, label: String)
```

#### Parameters

  - bpm: Beats Per Minute

</dd>
</dl>
