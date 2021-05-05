# MIDISystemRealTimeObserver

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI System Real Time Observer

``` swift
public protocol MIDISystemRealTimeObserver 
```

</dd>
</dl>

## Default Implementations

### `isEqualTo(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equality check

``` swift
public func isEqualTo(_ listener: MIDISystemRealTimeObserver) -> Bool 
```

#### Parameters

  - listener: MIDI System Real-Time Observer

#### Returns

Equality boolean

</dd>
</dl>

## Requirements

### startSRT(listener:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when a midi start system message is received

``` swift
func startSRT(listener: MIDISystemRealTimeListener)
```

#### Parameters

  - srtListener: MIDISRTListener

</dd>
</dl>

### stopSRT(listener:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when a midi stop system message is received
Stop should pause

``` swift
func stopSRT(listener: MIDISystemRealTimeListener)
```

#### Parameters

  - srtListener: MIDISRTListener

</dd>
</dl>

### continueSRT(listener:​)

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Called when a midi continue system message is received

``` swift
func continueSRT(listener: MIDISystemRealTimeListener)
```

#### Parameters

  - srtListener: MIDISRTListener

</dd>
</dl>
