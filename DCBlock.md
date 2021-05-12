# DCBlock

Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])  
Based on work by Perry Cook.

``` swift
public class DCBlock: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:)`

Initialize this filter node

``` swift
public init(
        _ input: Node
        ) 
```

#### Parameters

  - input: Input node to process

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
