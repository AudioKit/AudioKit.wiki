# ADSRView

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)

``` swift
public class ADSRView: NSView
```

</dd>
</dl>

## Inheritance

`NSView`, `UIView`

## Nested Type Aliases

### `ADSRCallback`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Type of function to call when values of the ADSR have changed

``` swift
public typealias ADSRCallback = (AUValue, AUValue, AUValue, AUValue) -> Void
```

</dd>
</dl>

## Initializers

### `init(callback:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Initialize the view, usually with a callback

``` swift
public init(callback: ADSRCallback? = nil)
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Initialization of the view from within interface builder

``` swift
public required init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

### `init(frame:callback:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Initialize with size and callback

``` swift
public init(frame: CGRect = CGRect(width: 440, height: 150), callback: @escaping ADSRCallback)
```

#### Parameters

  - frame: View size
  - callback: Callback to call as values change

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Required,  but unimplemented initializer

``` swift
public required init?(coder aDecoder: NSCoder)
```

#### Parameters

  - aDecoder: Decoder

</dd>
</dl>

## Properties

### `attackDuration`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Attack duration in seconds, Default:​ 0.1

``` swift
var attackDuration: AUValue = 0.100
```

</dd>
</dl>

### `decayDuration`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Decay duration in seconds, Default:​ 0.1

``` swift
var decayDuration: AUValue = 0.100
```

</dd>
</dl>

### `sustainLevel`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Sustain Level (0-1), Default:​ 0.5

``` swift
var sustainLevel: AUValue = 1.0
```

</dd>
</dl>

### `releaseDuration`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Release duration in seconds, Default:​ 0.1

``` swift
var releaseDuration: AUValue = 0.100
```

</dd>
</dl>

### `callback`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Function to call when the values of the ADSR changes

``` swift
var callback: ADSRCallback?
```

</dd>
</dl>

### `attackColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

/ Color Declarations
Color in the attack portion of the UI element

``` swift
var attackColor: UIColor = #colorLiteral(red: 0.767, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `decayColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the decay portion of the UI element

``` swift
var decayColor: UIColor = #colorLiteral(red: 0.942, green: 0.648, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `sustainColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the sustain portion of the UI element

``` swift
var sustainColor: UIColor = #colorLiteral(red: 0.320, green: 0.800, blue: 0.616, alpha: 1.000)
```

</dd>
</dl>

### `releaseColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the release portion of the UI element

``` swift
var releaseColor: UIColor = #colorLiteral(red: 0.720, green: 0.519, blue: 0.888, alpha: 1.000)
```

</dd>
</dl>

### `bgColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Background color

``` swift
var bgColor: UIColor = #colorLiteral(red: 0, green: 0, blue: 0, alpha: 1)
```

</dd>
</dl>

### `curveStrokeWidth`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Width of the envelope curve

``` swift
var curveStrokeWidth: CGFloat = 1
```

</dd>
</dl>

### `curveColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color of the envelope curve

``` swift
var curveColor: UIColor = .black
```

</dd>
</dl>

### `intrinsicContentSize`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Size of the view

``` swift
var intrinsicContentSize: CGSize
```

</dd>
</dl>

### `requiresConstraintBasedLayout`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Requeire a constraint based layout with interface builder

``` swift
var requiresConstraintBasedLayout: Bool
```

</dd>
</dl>

### `attackDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Attack Duration

``` swift
var attackDuration: AUValue = 0.1
```

</dd>
</dl>

### `decayDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Decay Duration

``` swift
var decayDuration: AUValue = 0.1
```

</dd>
</dl>

### `sustainLevel`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Sustain Level

``` swift
var sustainLevel: AUValue = 0.1
```

</dd>
</dl>

### `releaseDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Release Duration

``` swift
var releaseDuration: AUValue = 0.1
```

</dd>
</dl>

### `backgroundColor`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Background Color

``` swift
var backgroundColor = NSColor.black
```

</dd>
</dl>

### `callback`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Callback to call as parameters change

``` swift
var callback: ADSRCallback
```

</dd>
</dl>

## Methods

### `prepareForInterfaceBuilder()`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Perform necessary operation to allow the view to be rendered in interface builder

``` swift
override public func prepareForInterfaceBuilder()
```

</dd>
</dl>

### `touchesBegan(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle new touches

``` swift
override public func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)
```

</dd>
</dl>

### `touchesMoved(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle moving touches

``` swift
override public func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?)
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Draw the view

``` swift
override public func draw(_ rect: CGRect)
```

</dd>
</dl>

### `mouseDown(with:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

React to mouse down

``` swift
override public func mouseDown(with theEvent: NSEvent)
```

</dd>
</dl>

### `mouseDragged(with:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

React to mouse dragging

``` swift
override public func mouseDragged(with theEvent: NSEvent)
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Draw the ADSR View

``` swift
override public func draw(_ rect: CGRect)
```

#### Parameters

  - rect: Rectangle to draw in

</dd>
</dl>
