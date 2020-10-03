# MultitouchGestureRecognizer.MultitouchState

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The current gesture recognizer state, as it pertains to the `sustain` setting.

``` swift
public enum MultitouchState
```

</dd>
</dl>

## Enumeration Cases

### `ready`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

All touches are ended, and none are being sustained.

``` swift
case ready
```

</dd>
</dl>

### `live`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

One more more touches are currently in progress.

``` swift
case live
```

</dd>
</dl>

### `sustained`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

All touches have ended, but one or more is being retained in the `touches` collection
thanks to the `sustain` setting.

``` swift
case sustained
```

</dd>
</dl>
