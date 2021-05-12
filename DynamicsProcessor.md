# DynamicsProcessor

AudioKit version of Apple's DynamicsProcessor Audio Unit

``` swift
public class DynamicsProcessor: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:threshold:headRoom:expansionRatio:expansionThreshold:attackTime:releaseTime:masterGain:)`

Initialize the dynamics processor node

``` swift
public init(
        _ input: Node,
        threshold: AUValue = thresholdDef.defaultValue,
        headRoom: AUValue = headRoomDef.defaultValue,
        expansionRatio: AUValue = expansionRatioDef.defaultValue,
        expansionThreshold: AUValue = expansionThresholdDef.defaultValue,
        attackTime: AUValue = attackTimeDef.defaultValue,
        releaseTime: AUValue = releaseTimeDef.defaultValue,
        masterGain: AUValue = masterGainDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - threshold: Threshold (decibels) ranges from -40 to 20 (Default: -20)
  - headRoom: Head Room (decibels) ranges from 0.1 to 40.0 (Default: 5)
  - expansionRatio: Expansion Ratio (rate) ranges from 1 to 50.0 (Default: 2)
  - expansionThreshold: Expansion Threshold (decibels) ranges from 1 to 50.0 (Default: 2)
  - attackTime: Attack Time (seconds) ranges from 0.0001 to 0.2 (Default: 0.001)
  - releaseTime: Release Time (seconds) ranges from 0.01 to 3 (Default: 0.05)
  - masterGain: Master Gain (decibels) ranges from -40 to 40 (Default: 0)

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

### `thresholdDef`

Specification details for threshold

``` swift
public static let thresholdDef 
```

### `threshold`

Threshold (decibels) ranges from -40 to 20 (Default:​ -20)

``` swift
@Parameter(thresholdDef) public var threshold: AUValue
```

### `headRoomDef`

Specification details for headRoom

``` swift
public static let headRoomDef 
```

### `headRoom`

Head Room (decibels) ranges from 0.1 to 40.0 (Default:​ 5)

``` swift
@Parameter(headRoomDef) public var headRoom: AUValue
```

### `expansionRatioDef`

Specification details for expansionRatio

``` swift
public static let expansionRatioDef 
```

### `expansionRatio`

Expansion Ratio (rate) ranges from 1 to 50.0 (Default:​ 2)

``` swift
@Parameter(expansionRatioDef) public var expansionRatio: AUValue
```

### `expansionThresholdDef`

Specification details for expansionThreshold

``` swift
public static let expansionThresholdDef 
```

### `expansionThreshold`

Expansion Threshold (decibels) ranges from 1 to 50.0 (Default:​ 2)

``` swift
@Parameter(expansionThresholdDef) public var expansionThreshold: AUValue
```

### `attackTimeDef`

Specification details for attackTime

``` swift
public static let attackTimeDef 
```

### `attackTime`

Attack Time (seconds) ranges from 0.0001 to 0.2 (Default:​ 0.001)

``` swift
@Parameter(attackTimeDef) public var attackTime: AUValue
```

### `releaseTimeDef`

Specification details for releaseTime

``` swift
public static let releaseTimeDef 
```

### `releaseTime`

Release Time (seconds) ranges from 0.01 to 3 (Default:​ 0.05)

``` swift
@Parameter(releaseTimeDef) public var releaseTime: AUValue
```

### `masterGainDef`

Specification details for masterGain

``` swift
public static let masterGainDef 
```

### `masterGain`

Master Gain (decibels) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter(masterGainDef) public var masterGain: AUValue
```

### `compressionAmount`

Compression Amount (dB) read only

``` swift
public var compressionAmount: AUValue 
```

### `inputAmplitude`

Input Amplitude (dB) read only

``` swift
public var inputAmplitude: AUValue 
```

### `outputAmplitude`

Output Amplitude (dB) read only

``` swift
public var outputAmplitude: AUValue 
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
