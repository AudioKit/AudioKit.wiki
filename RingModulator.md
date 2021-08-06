# RingModulator

AudioKit version of Apple's RingModulator Audio Unit

``` swift
public class RingModulator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:ringModFreq1:ringModFreq2:ringModBalance:finalMix:)`

Initialize the ring modulator node

``` swift
public init(
        _ input: Node,
        ringModFreq1: AUValue = ringModFreq1Def.defaultValue,
        ringModFreq2: AUValue = ringModFreq2Def.defaultValue,
        ringModBalance: AUValue = ringModBalanceDef.defaultValue,
        finalMix: AUValue = finalMixDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - ringModFreq1: Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModFreq2: Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModBalance: Ring Mod Balance (Percent) ranges from 0 to 100 (Default: 50)
  - finalMix: Final Mix (Percent) ranges from 0 to 100 (Default: 50)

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

### `ringModFreq1Def`

Specification details for ringModFreq1

``` swift
public static let ringModFreq1Def 
```

### `ringModFreq1`

Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default:​ 100)

``` swift
@Parameter(ringModFreq1Def) public var ringModFreq1: AUValue
```

### `ringModFreq2Def`

Specification details for ringModFreq2

``` swift
public static let ringModFreq2Def 
```

### `ringModFreq2`

Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default:​ 100)

``` swift
@Parameter(ringModFreq2Def) public var ringModFreq2: AUValue
```

### `ringModBalanceDef`

Specification details for ringModBalance

``` swift
public static let ringModBalanceDef 
```

### `ringModBalance`

Ring Mod Balance (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(ringModBalanceDef) public var ringModBalance: AUValue
```

### `finalMixDef`

Specification details for finalMix

``` swift
public static let finalMixDef 
```

### `finalMix`

Final Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(finalMixDef) public var finalMix: AUValue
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
