# AudioUnitPropertyListener

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Listener to properties in an audio unit

``` swift
public struct AudioUnitPropertyListener 
```

</dd>
</dl>

## Nested Type Aliases

### `AudioUnitPropertyListenerCallback`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Property listener callback type

``` swift
public typealias AudioUnitPropertyListenerCallback = (
        _ audioUnit: AudioUnit,
        _ property: AudioUnitPropertyID
    ) -> Void
```

</dd>
</dl>

## Initializers

### `init(callback:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Initialize the listener with a callback

``` swift
public init(callback: @escaping AudioUnitPropertyListenerCallback) 
```

</dd>
</dl>
