# Distortion

AudioKit version of Apple's Distortion Audio Unit

``` swift
public class Distortion: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:delay:decay:delayMix:ringModFreq1:ringModFreq2:ringModBalance:ringModMix:decimation:rounding:decimationMix:linearTerm:squaredTerm:cubicTerm:polynomialMix:softClipGain:finalMix:)`

Initialize the distortion node

``` swift
public init(
        _ input: Node,
        delay: AUValue = delayDef.defaultValue,
        decay: AUValue = decayDef.defaultValue,
        delayMix: AUValue = delayMixDef.defaultValue,
        ringModFreq1: AUValue = ringModFreq1Def.defaultValue,
        ringModFreq2: AUValue = ringModFreq2Def.defaultValue,
        ringModBalance: AUValue = ringModBalanceDef.defaultValue,
        ringModMix: AUValue = ringModMixDef.defaultValue,
        decimation: AUValue = decimationDef.defaultValue,
        rounding: AUValue = roundingDef.defaultValue,
        decimationMix: AUValue = decimationMixDef.defaultValue,
        linearTerm: AUValue = linearTermDef.defaultValue,
        squaredTerm: AUValue = squaredTermDef.defaultValue,
        cubicTerm: AUValue = cubicTermDef.defaultValue,
        polynomialMix: AUValue = polynomialMixDef.defaultValue,
        softClipGain: AUValue = softClipGainDef.defaultValue,
        finalMix: AUValue = finalMixDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - delay: Delay (Milliseconds) ranges from 0.1 to 500 (Default: 0.1)
  - decay: Decay (Rate) ranges from 0.1 to 50 (Default: 1.0)
  - delayMix: Delay Mix (Percent) ranges from 0 to 100 (Default: 50)
  - ringModFreq1: Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModFreq2: Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModBalance: Ring Mod Balance (Percent) ranges from 0 to 100 (Default: 50)
  - ringModMix: Ring Mod Mix (Percent) ranges from 0 to 100 (Default: 0)
  - decimation: Decimation (Percent) ranges from 0 to 100 (Default: 50)
  - rounding: Rounding (Percent) ranges from 0 to 100 (Default: 0)
  - decimationMix: Decimation Mix (Percent) ranges from 0 to 100 (Default: 50)
  - linearTerm: Linear Term (Percent) ranges from 0 to 100 (Default: 50)
  - squaredTerm: Squared Term (Percent) ranges from 0 to 100 (Default: 50)
  - cubicTerm: Cubic Term (Percent) ranges from 0 to 100 (Default: 50)
  - polynomialMix: Polynomial Mix (Percent) ranges from 0 to 100 (Default: 50)
  - softClipGain: Soft Clip Gain (decibels) ranges from -80 to 20 (Default: -6)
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

### `delayDef`

Specification details for delay

``` swift
public static let delayDef 
```

### `delay`

Delay (Milliseconds) ranges from 0.1 to 500 (Default:​ 0.1)

``` swift
@Parameter(delayDef) public var delay: AUValue
```

### `decayDef`

Specification details for decay

``` swift
public static let decayDef 
```

### `decay`

Decay (Rate) ranges from 0.1 to 50 (Default:​ 1.0)

``` swift
@Parameter(decayDef) public var decay: AUValue
```

### `delayMixDef`

Specification details for delayMix

``` swift
public static let delayMixDef 
```

### `delayMix`

Delay Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(delayMixDef) public var delayMix: AUValue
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

### `ringModMixDef`

Specification details for ringModMix

``` swift
public static let ringModMixDef 
```

### `ringModMix`

Ring Mod Mix (Percent) ranges from 0 to 100 (Default:​ 0)

``` swift
@Parameter(ringModMixDef) public var ringModMix: AUValue
```

### `decimationDef`

Specification details for decimation

``` swift
public static let decimationDef 
```

### `decimation`

Decimation (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(decimationDef) public var decimation: AUValue
```

### `roundingDef`

Specification details for rounding

``` swift
public static let roundingDef 
```

### `rounding`

Rounding (Percent) ranges from 0 to 100 (Default:​ 0)

``` swift
@Parameter(roundingDef) public var rounding: AUValue
```

### `decimationMixDef`

Specification details for decimationMix

``` swift
public static let decimationMixDef 
```

### `decimationMix`

Decimation Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(decimationMixDef) public var decimationMix: AUValue
```

### `linearTermDef`

Specification details for linearTerm

``` swift
public static let linearTermDef 
```

### `linearTerm`

Linear Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(linearTermDef) public var linearTerm: AUValue
```

### `squaredTermDef`

Specification details for squaredTerm

``` swift
public static let squaredTermDef 
```

### `squaredTerm`

Squared Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(squaredTermDef) public var squaredTerm: AUValue
```

### `cubicTermDef`

Specification details for cubicTerm

``` swift
public static let cubicTermDef 
```

### `cubicTerm`

Cubic Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(cubicTermDef) public var cubicTerm: AUValue
```

### `polynomialMixDef`

Specification details for polynomialMix

``` swift
public static let polynomialMixDef 
```

### `polynomialMix`

Polynomial Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(polynomialMixDef) public var polynomialMix: AUValue
```

### `softClipGainDef`

Specification details for softClipGain

``` swift
public static let softClipGainDef 
```

### `softClipGain`

Soft Clip Gain (decibels) ranges from -80 to 20 (Default:​ -6)

``` swift
@Parameter(softClipGainDef) public var softClipGain: AUValue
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
