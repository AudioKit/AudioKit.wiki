# Reverb

AudioKit version of Apple's Reverb Audio Unit

``` swift
public class Reverb: Node 
```

## Inheritance

[`Node`](./Node)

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

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode
```

### `dryWetMix`

Dry/Wet Mix (Default 0.5)

``` swift
public var dryWetMix: AUValue = 0.5 
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public internal(set) var isStarted = true
```

## Methods

### `start()`

Start the node

``` swift
public func start() 
```

### `stop()`

Stop the node

``` swift
public func stop() 
```

### `play()`

Play the node

``` swift
public func play() 
```

### `bypass()`

Bypass the node

``` swift
public func bypass() 
```

### `loadFactoryPreset(_:)`

Load an Apple Factory Preset

``` swift
public func loadFactoryPreset(_ preset: AVAudioUnitReverbPreset) 
```
