# Settings.SessionCategory

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Enum of available AVAudioSession Categories

``` swift
public enum SessionCategory: Int, CustomStringConvertible 
```

</dd>
</dl>

## Inheritance

`CustomStringConvertible`, `Int`

## Enumeration Cases

### `ambient`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Audio silenced by silent switch and screen lock - audio is mixable

``` swift
case ambient
```

</dd>
</dl>

### `soloAmbient`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Audio is silenced by silent switch and screen lock - audio is non mixable

``` swift
case soloAmbient
```

</dd>
</dl>

### `playback`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Audio is not silenced by silent switch and screen lock - audio is non mixable

``` swift
case playback
```

</dd>
</dl>

### `record`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Silences playback audio

``` swift
case record
```

</dd>
</dl>

### `playAndRecord`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Audio is not silenced by silent switch and screen lock - audio is non mixable.
To allow mixing see AVAudioSessionCategoryOptionMixWithOthers.

``` swift
case playAndRecord
```

</dd>
</dl>

### `audioProcessing`

<dl>
<dt><code>!os(macOS), !os(tvOS)</code></dt>
<dd>

Disables playback and recording; deprecated in iOS 10, unavailable on tvOS

``` swift
case audioProcessing
```

</dd>
</dl>

### `multiRoute`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Use to multi-route audio. May be used on input, output, or both.

``` swift
case multiRoute
```

</dd>
</dl>

## Properties

### `description`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Printout string

``` swift
public var description: String 
```

</dd>
</dl>

### `avCategory`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

AV Audio Session Category

``` swift
public var avCategory: AVAudioSession.Category 
```

</dd>
</dl>
