# MIDIClockListener

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

This class is used to count midi clock events and inform observers
every 24 pulses (1 quarter note)

``` swift
public class MIDIClockListener: NSObject 
```

If you wish to observer its events, then add your own MIDIBeatObserver

</dd>
</dl>

## Inheritance

[`MIDIBeatObserver`](./MIDIBeatObserver), [`MIDISystemRealTimeObserver`](./MIDISystemRealTimeObserver), [`MIDITempoObserver`](./MIDITempoObserver), `NSObject`

## Properties

### `quarterNoteQuantumCounter`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Count of 24 quantums per quarter note

``` swift
public var quarterNoteQuantumCounter: MIDIByte = 0
```

</dd>
</dl>

### `quantumCounter`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

number of all time quantum F8 MIDI Clock messages seen

``` swift
public var quantumCounter: UInt64 = 0
```

</dd>
</dl>

### `sppMIDIBeatCounter`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

6 F8 MIDI Clock messages = 1 SPP MIDI Beat

``` swift
public var sppMIDIBeatCounter: UInt64 = 0
```

</dd>
</dl>

### `sppMIDIBeatQuantumCounter`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

6 F8 MIDI Clock quantum messages = 1 SPP MIDI Beat

``` swift
public var sppMIDIBeatQuantumCounter: MIDIByte = 0
```

</dd>
</dl>

### `fourCount`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

1, 2, 3, 4 , 1, 2, 3, 4 - quarter note counter

``` swift
public var fourCount: MIDIByte = 0
```

</dd>
</dl>

## Methods

### `addObserver(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add MIDI beat observer

``` swift
public func addObserver(_ observer: MIDIBeatObserver) 
```

#### Parameters

  - observer: MIDI Beat observer to add

</dd>
</dl>

### `removeObserver(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove MIDI beat observer

``` swift
public func removeObserver(_ observer: MIDIBeatObserver) 
```

#### Parameters

  - observer: MIDI Beat observer to remove

</dd>
</dl>

### `removeAllObservers()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all MIDI Beat observers

``` swift
public func removeAllObservers() 
```

</dd>
</dl>

### `midiClockFollowerMode()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Resets the quantumc ounter

``` swift
public func midiClockFollowerMode() 
```

</dd>
</dl>

### `midiClockLeaderEnabled()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Resets the quantum counter

``` swift
public func midiClockLeaderEnabled() 
```

</dd>
</dl>

### `stopSRT(listener:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop MIDI System Real-time listener

``` swift
public func stopSRT(listener: MIDISystemRealTimeListener) 
```

#### Parameters

  - listener: MIDI System Real-time Listener

</dd>
</dl>

### `startSRT(listener:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start MIDI System Real-time listener

``` swift
public func startSRT(listener: MIDISystemRealTimeListener) 
```

#### Parameters

  - listener: MIDI System Real-time Listener

</dd>
</dl>

### `continueSRT(listener:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Continue MIDI System Real-time listener

``` swift
public func continueSRT(listener: MIDISystemRealTimeListener) 
```

#### Parameters

  - listener: MIDI System Real-time Listener

</dd>
</dl>
