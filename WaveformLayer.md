# WaveformLayer

A CAShapeLayer rendering of a mono waveform. Can be updated on any thread.

``` swift
public class WaveformLayer: CAShapeLayer
```

## Inheritance

`CAShapeLayer`

## Initializers

### `init(table:size:fillColor:strokeColor:backgroundColor:opacity:isMirrored:)`

Initialize with all parameters

``` swift
public convenience init(table: [Float], size: CGSize? = nil, fillColor: CGColor? = nil, strokeColor: CGColor? = nil, backgroundColor: CGColor? = nil, opacity: Float = 1, isMirrored: Bool = false)
```

#### Parameters

  - table: Array of floats
  - size: Layer size
  - fillColor: Fill Color
  - strokeColor: Stroke color
  - backgroundColor: Backround color
  - opacity: Opacity
  - isMirrored: Whether or not to display mirrored

## Properties

### `allowActions`

controls whether to use the default CoreAnimation actions or not for property transitions

``` swift
var allowActions: Bool = true
```

### `isMirrored`

Mirrored is the traditional DAW display

``` swift
var isMirrored: Bool = true
```

### `table`

Array of float values

``` swift
var table: [Float]?
```

### `isEmpty`

Does this contain any information

``` swift
var isEmpty: Bool
```

## Methods

### `action(forKey:)`

controls whether to use the default CoreAnimation actions or not for property transitions

``` swift
override public func action(forKey event: String) -> CAAction?
```

### `updateLayer()`

Update layer

``` swift
public func updateLayer()
```

### `updateLayer(with:)`

Update layer with size

``` swift
public func updateLayer(with size: CGSize)
```

#### Parameters

  - size: Size of layer

### `dispose()`

Remove all data

``` swift
public func dispose()
```
