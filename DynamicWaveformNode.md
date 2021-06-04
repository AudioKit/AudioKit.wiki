# DynamicWaveformNode

Protocol mostly to support DynamicOscillator in SoundpipeAudioKit, but could be used elsewhere

``` swift
public protocol DynamicWaveformNode: Node 
```

## Inheritance

[`Node`](./Node)

## Requirements

### setWaveform(\_:​)

Sets the wavetable

``` swift
func setWaveform(_ waveform: Table)
```

#### Parameters

  - waveform: The tablve

### getWaveformValues()

Gets the floating point values stored in the wavetable

``` swift
func getWaveformValues() -> [Float]
```

### setWaveformUpdateHandler(\_:​)

Set the waveform change handler

``` swift
func setWaveformUpdateHandler(_ handler: @escaping ([Float]) -> Void)
```

#### Parameters

  - handler: Closure with an array of floats as the argument
