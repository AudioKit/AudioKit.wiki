# MultitouchGestureRecognizerDelegate

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Extension of `UIGestureRecognizerDelegate` which allows the delegate to receive messages relating to
individual touches. The `delegate` property can be set to a class
implementing `MultitouchGestureRecognizerDelegate` and it will receive these messages.

``` swift
@objc public protocol MultitouchGestureRecognizerDelegate: UIGestureRecognizerDelegate
```

</dd>
</dl>

## Inheritance

`UIGestureRecognizerDelegate`

## Optional Requirements

### multitouchGestureRecognizer(\_:​touchDidBegin:​)

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Called when a touch is started.

``` swift
@objc optional func multitouchGestureRecognizer(_ gestureRecognizer: MultitouchGestureRecognizer, touchDidBegin touch: UITouch)
```

</dd>
</dl>

### multitouchGestureRecognizer(\_:​touchDidMove:​)

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Called when a touch is updates.

``` swift
@objc optional func multitouchGestureRecognizer(_ gestureRecognizer: MultitouchGestureRecognizer, touchDidMove touch: UITouch)
```

</dd>
</dl>

### multitouchGestureRecognizer(\_:​touchDidCancel:​)

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Called when a touch is cancelled.

``` swift
@objc optional func multitouchGestureRecognizer(_ gestureRecognizer: MultitouchGestureRecognizer, touchDidCancel touch: UITouch)
```

</dd>
</dl>

### multitouchGestureRecognizer(\_:​touchDidEnd:​)

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Called when a touch is ended.

``` swift
@objc optional func multitouchGestureRecognizer(_ gestureRecognizer: MultitouchGestureRecognizer, touchDidEnd touch: UITouch)
```

</dd>
</dl>
