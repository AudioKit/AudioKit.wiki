# MatrixMixer

``` swift
public class MatrixMixer: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:)`

``` swift
public init(_ inputs: [Node]) 
```

## Properties

### `connections`

``` swift
public var connections: [Node] 
```

### `avAudioNode`

``` swift
public var avAudioNode: AVAudioNode 
```

### `unit`

``` swift
public let unit 
```

### `masterVolume`

Matrix Mixer master volume
This is by default set to 0

``` swift
public var masterVolume: Float 
```

### `inputChannelCount`

Returns number of input channels in matrix mixer

``` swift
public var inputChannelCount: AVAudioChannelCount 
```

### `outputChannelCount`

Returns number of output channels in matrix mixer

``` swift
public var outputChannelCount: AVAudioChannelCount 
```

### `matrixLevels`

Returns matrix mixer levels 2 dimensional array.
For more info about the format, see `kAudioUnitProperty_MatrixLevels` documentation.

``` swift
public var matrixLevels: [[Float32]] 
```

## Methods

### `unmuteAllInputsAndOutputs()`

Matrix Mixer by default starts with all volumes set to 0
Convenience method to unmute all inputs and outputs
It is important to do this after the engine has started
and node was connected. Otherwise, it will have no effect.

``` swift
public func unmuteAllInputsAndOutputs() 
```

### `set(volume:inputChannelIndex:)`

``` swift
public func set(volume: Float, inputChannelIndex: Int) 
```

### `set(volume:outputChannelIndex:)`

Set volume of channel
To map input channel 0 to output channel 1, use (0, 1) crosspoint

``` swift
public func set(volume: Float, outputChannelIndex: Int) 
```

### `set(volume:atCrosspoints:)`

Set volume at crosspoint
To map input channel 0 to output channel 1, use (0, 1) crosspoint

``` swift
public func set(volume: Float, atCrosspoints crosspoints: [(Int, Int)]) 
```

### `printMatrixLevels()`

It might be tricky to configure matrix mixer properly.
Convenience method to print matrix levels and help you debugging.

``` swift
public func printMatrixLevels() 
```
