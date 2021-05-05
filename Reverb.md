# Reverb

AudioKit version of Apple's Reverb Audio Unit

``` swift
public class Reverb: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:dryWetMix:)`

Initialize the reverb node

``` swift
public init(_ input: Node, dryWetMix: AUValue = 0.5) 
```

#### Parameters

  - input: Node to reverberate
  - dryWetMix: Amount of processed signal (Default: 0.5, Range: 0 - 1)

## Properties

### `dryWetMix`

Dry/Wet Mix (Default 0.5)

``` swift
public var dryWetMix: AUValue = 0.5 
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted = true
```

## Methods

### `loadFactoryPreset(_:)`

Load an Apple Factory Preset

``` swift
public func loadFactoryPreset(_ preset: AVAudioUnitReverbPreset) 
```

### `start()`

Function to start, play, or activate the node, all do the same thing

``` swift
public func start() 
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
public func stop() 
```
