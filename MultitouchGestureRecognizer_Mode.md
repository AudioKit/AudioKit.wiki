# MultitouchGestureRecognizer.Mode

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Denotes the way the list of touches is managed.

``` swift
public enum Mode
```

</dd>
</dl>

## Enumeration Cases

### `stack`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The first touch in is the first touch out.

``` swift
case stack
```

</dd>
</dl>

### `queue`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The first touch in is the last touch out.

``` swift
case queue
```

</dd>
</dl>
