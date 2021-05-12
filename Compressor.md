# Compressor

AudioKit version of Apple's Compressor Audio Unit

``` swift
public class Compressor: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:threshold:headRoom:attackTime:releaseTime:masterGain:)`

Initialize the compressor node

``` swift
public init(
        _ input: Node,
        threshold: AUValue = thresholdDef.defaultValue,
        headRoom: AUValue = headRoomDef.defaultValue,
        attackTime: AUValue = attackTimeDef.defaultValue,
        releaseTime: AUValue = releaseTimeDef.defaultValue,
        masterGain: AUValue = masterGainDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - threshold: Threshold (decibels) ranges from -40 to 20 (Default: -20)
  - headRoom: Head Room (decibels) ranges from 0.1 to 40.0 (Default: 5)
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
