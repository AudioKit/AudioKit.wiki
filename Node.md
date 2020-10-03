# Node

AudioKIt connection point

``` swift
open class Node
```

## Initializers

### `init(avAudioUnit:)`

Initialize the node from an AVAudioUnit

``` swift
public init(avAudioUnit: AVAudioUnit)
```

#### Parameters

  - avAudioUnit: AVAudioUnit to initialize with

### `init(avAudioNode:)`

Initialize the node from an AVAudioNode

``` swift
public init(avAudioNode: AVAudioNode)
```

#### Parameters

  - avAudioNode: AVAudioNode to initialize with

## Properties

### `avAudioNode`

The internal AVAudioEngine AVAudioNode

``` swift
var avAudioNode: AVAudioNode
```

### `avAudioUnit`

The internal AVAudioUnit, which is a subclass of AVAudioNode with more capabilities

``` swift
var avAudioUnit: AVAudioUnit?
```

### `avAudioUnitOrNode`

Returns either the avAudioUnit or avAudioNode (prefers the avAudioUnit if it exists)

``` swift
var avAudioUnitOrNode: AVAudioNode
```

## Methods

### `reset()`

Reset the internal state of the unit
Fixes issues such as https:​//github.com/AudioKit/AudioKit/issues/2046

``` swift
public func reset()
```
