# STKBase

Superclass for STK physical models, do not use directly

``` swift
public class STKBase: Node, MIDITriggerable  
```

## Inheritance

[`MIDITriggerable`](./MIDITriggerable), [`Node`](./Node)

## Initializers

### `init(_:)`

Initialize the STK Clarinet model

``` swift
public init(_ code: String) 
```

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
