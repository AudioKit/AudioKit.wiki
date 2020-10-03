# TableView

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Displays the values in the table into a nice graph

``` swift
public class TableView: NSView
```

</dd>
</dl>

## Inheritance

`NSView`, `UIView`

## Initializers

### `init(_:frame:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Initialize the table view

``` swift
public init(_ table: Table, frame: CGRect = CGRect(x: 0, y: 0, width: 440, height: 150))
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Required initializer

``` swift
public required init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

### `init(_:frame:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Initialize the table view with table and size

``` swift
public init(_ table: Table, frame: CGRect = CGRect(width: 440, height: 150))
```

#### Parameters

  - table: Table to view
  - frame: Display area

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Required but unimplemented initializer

``` swift
required public init?(coder aDecoder: NSCoder)
```

#### Parameters

  - aDecoder: Decoder

</dd>
</dl>

## Properties

### `table`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Table to view

``` swift
var table: Table
```

</dd>
</dl>

### `absmax`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Maximum absolute value

``` swift
var absmax: Double = 1.0
```

</dd>
</dl>

## Methods

### `draw(_:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Draw the table view

``` swift
public override func draw(_ rect: CGRect)
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Draw table view in  a rectange

``` swift
override public func draw(_ rect: CGRect)
```

#### Parameters

  - rect: Rectangle to draw in

</dd>
</dl>
