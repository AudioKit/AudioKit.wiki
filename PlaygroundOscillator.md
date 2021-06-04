# PlaygroundOscillator

Pure Swift oscillator

``` swift
@available(macOS 10.15, iOS 13.0, tvOS 13.0, *)
public class PlaygroundOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(waveform:frequency:amplitude:)`

Initialize the pure Swift oscillator, suitable for Playgrounds

``` swift
public init(waveform: Table = Table(.sine), frequency: AUValue = 440, amplitude: AUValue = 1) 
```

#### Parameters

  - waveform: Shape of the oscillator waveform
  - frequency: Pitch in Hz
  - amplitude: Volume, usually 0-1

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

### `frequency`

Pitch in Hz

``` swift
public var frequency: Float = 440
```

### `amplitude`

Volume usually 0-1

``` swift
public var amplitude: AUValue = 1
```
