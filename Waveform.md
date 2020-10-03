# Waveform

Container CALayer based class for multiple CAWaveformLayers

``` swift
public class Waveform: CALayer
```

## Inheritance

`CALayer`

## Initializers

### `init(channels:size:waveformColor:backgroundColor:)`

Initialize with parameters

``` swift
public convenience init(channels: Int = 2, size: CGSize? = nil, waveformColor: CGColor? = nil, backgroundColor: CGColor? = nil)
```

#### Parameters

  - channels: Channel count
  - size: Rectangular size
  - waveformColor: Foreground color
  - backgroundColor: Background color

## Properties

### `allowActions`

controls whether to use the default CoreAnimation actions or not for property transitions

``` swift
var allowActions: Bool = true
```

### `plots`

Array of waveform layers

``` swift
var plots
```

### `samplesPerPixel`

Number of samples per pixel

``` swift
var samplesPerPixel: Int = 0
```

### `channels`

Number of channels

``` swift
var channels: Int = 2
```

### `minimumStereoHeight`

Minimum height when in stereo

``` swift
var minimumStereoHeight: CGFloat = 50
```

### `showStereo`

Whether or not to display as stereo

``` swift
var showStereo: Bool = true
```

### `isMirrored`

show the negative view as well. false saves space

``` swift
var isMirrored: Bool = true
```

### `waveformOpacity`

Opacity

``` swift
var waveformOpacity: Float = 1
```

### `waveformColor`

Color

``` swift
var waveformColor: CGColor
```

### `isReversed`

Reverse the waveform

``` swift
var isReversed: Bool = false
```

### `flipStereo`

display channels backwards, so Right first

``` swift
var flipStereo: Bool = false
```

### `mixToMono`

Whether or not to mix down to a mono view

``` swift
var mixToMono: Bool = false
```

## Methods

### `action(forKey:)`

controls whether to use the default CoreAnimation actions or not for property transitions

``` swift
override public func action(forKey event: String) -> CAAction?
```

### `updateLayer()`

Upodate layers

``` swift
public func updateLayer()
```

### `fill(with:)`

Fill with new data, can be called from any thread

``` swift
public func fill(with data: FloatChannelData)
```

#### Parameters

  - data: Float channel data

### `duplicate()`

Create a copy

``` swift
public func duplicate() -> Waveform?
```

#### Returns

New waveform

### `dispose()`

Remove all plots from view

``` swift
public func dispose()
```
