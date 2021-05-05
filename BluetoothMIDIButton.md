# BluetoothMIDIButton

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

A button that will pull up a Bluetooth MIDI menu

``` swift
public class BluetoothMIDIButton: UIButton 
```

</dd>
</dl>

## Inheritance

`UIButton`

## Methods

### `centerPopupIn(view:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

Use this when your button's superview is not the entire screen, or when you prefer
the aesthetics of a centered popup window to one with an arrow pointing to your button

``` swift
public func centerPopupIn(view: UIView) 
```

</dd>
</dl>

### `touchesEnded(_:with:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

Pull up a popover controller when the button is released

``` swift
public override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) 
```

</dd>
</dl>
