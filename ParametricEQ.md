# ParametricEQ

AudioKit version of Apple's ParametricEQ Audio Unit

``` swift
public class ParametricEQ: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:centerFreq:q:gain:)`

Initialize the parametric eq node

``` swift
public init(
        _ input: Node,
        centerFreq: AUValue = centerFreqDef.defaultValue,
        q: AUValue = qDef.defaultValue,
        gain: AUValue = gainDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - centerFreq: Center Freq (Hertz) ranges from 20 to 22050 (Default: 2000)
  - q: Q (Hertz) ranges from 0.1 to 20 (Default: 1.0)
  - gain: Gain (decibels) ranges from -20 to 20 (Default: 0)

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

### `centerFreqDef`

Specification details for centerFreq

``` swift
public static let centerFreqDef 
```

### `centerFreq`

Center Freq (Hertz) ranges from 20 to 22050 (Default:​ 2000)

``` swift
@Parameter(centerFreqDef) public var centerFreq: AUValue
```

### `qDef`

Specification details for q

``` swift
public static let qDef 
```

### `q`

Q (Hertz) ranges from 0.1 to 20 (Default:​ 1.0)

``` swift
@Parameter(qDef) public var q: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

Gain (decibels) ranges from -20 to 20 (Default:​ 0)

``` swift
@Parameter(gainDef) public var gain: AUValue
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted = true
```

## Methods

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
