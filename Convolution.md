# Convolution

This module will perform partitioned convolution on an input signal using an
ftable as an impulse response.
TOOD:​ This node needs to be tested

``` swift
public class Convolution: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:impulseResponseFileURL:partitionLength:)`

Initialize this convolution node

``` swift
public init(_ input: Node,
                impulseResponseFileURL: URL,
                partitionLength: Int = 2_048
    ) 
```

#### Parameters

  - partitionLength: Partition length (in samples). Must be a power of 2. Lower values will add less latency, at the cost of requiring more CPU power.

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```
