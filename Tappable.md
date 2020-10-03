# Tappable

Protocol to allow nodes to be tapped using AudioKit's tapping system (not AVAudioEngine's installTap)

``` swift
public protocol Tappable
```

## Requirements

### installTap()

Install tap on this node

``` swift
func installTap()
```

### removeTap()

Remove tap on this node

``` swift
func removeTap()
```

### getTapData(sampleCount:​)

Get the latest data for this node

``` swift
func getTapData(sampleCount: Int) -> FloatChannelData
```

#### Parameters

  - sampleCount: Number of samples to retrieve

#### Returns

Float channel data for two channels
