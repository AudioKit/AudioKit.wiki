# MultitouchGestureRecognizer

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

`UIGestureRecognizer` subclass which tracks the state of individual touches.

``` swift
public class MultitouchGestureRecognizer: UIGestureRecognizer
```

</dd>
</dl>

## Inheritance

`UIGestureRecognizer`

## Properties

### `mode`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The touch management mode.

``` swift
var mode: Mode = .stack
```

</dd>
</dl>

### `count`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The maximum number of touches allowed in the stack/queue. Defaults to `0`, signifying unlimited touches.
If `count` is decreased past the current number of touches, any excess touches will be ended immediately.

``` swift
var count: Int = 0
```

</dd>
</dl>

### `sustain`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

If `sustain` is set to `true`, when touches end they will be retained in `touches` until such time as all
touches have ended and a new touch begins.
If `sustain` is switched from `true` to `false`, any currently sustained touches will be ended immediately.

``` swift
var sustain: Bool = true
```

</dd>
</dl>

### `touches`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The currently tracked collection of touches. May contain touches after they have ended,
if `sustain` is set to `true`.

``` swift
var touches
```

</dd>
</dl>

### `multitouchState`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The current multitouch gesture recognizer state.

``` swift
var multitouchState: MultitouchState
```

</dd>
</dl>

### `centroid`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The average of all touch locations in the current view.

``` swift
var centroid: CGPoint?
```

</dd>
</dl>

### `previousCentroid`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

The average of all previous touch locations in the current view.

``` swift
var previousCentroid: CGPoint?
```

</dd>
</dl>

## Methods

### `touchesBegan(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle new touches

``` swift
public override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent)
```

</dd>
</dl>

### `touchesMoved(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle moved touches

``` swift
public override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent)
```

</dd>
</dl>

### `touchesCancelled(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle cancelled touches

``` swift
public override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent)
```

</dd>
</dl>

### `touchesEnded(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle ended touches

``` swift
public override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent)
```

</dd>
</dl>
