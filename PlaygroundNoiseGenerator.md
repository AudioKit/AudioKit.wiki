# PlaygroundNoiseGenerator

Pure Swift Noise Generator

``` swift
@available(macOS 10.15, iOS 13.0, tvOS 13.0, *)
public class PlaygroundNoiseGenerator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(amplitude:)`

Initialize the pure Swift noise generator, suitable for Playgrounds

``` swift
public init(amplitude: AUValue = 1) 
```

#### Parameters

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

### `amplitude`

Volume usually 0-1

``` swift
public var amplitude: AUValue = 1
```
