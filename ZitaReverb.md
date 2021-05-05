# ZitaReverb

8 FDN stereo zitareverb algorithm, imported from Faust.

``` swift
public class ZitaReverb: Node, AudioUnitContainer, Toggleable 
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:predelay:crossoverFrequency:lowReleaseTime:midReleaseTime:dampingFrequency:equalizerFrequency1:equalizerLevel1:equalizerFrequency2:equalizerLevel2:dryWetMix:)`

Initialize this reverb node

``` swift
public init(
        _ input: Node,
        predelay: AUValue = 60.0,
        crossoverFrequency: AUValue = 200.0,
        lowReleaseTime: AUValue = 3.0,
        midReleaseTime: AUValue = 2.0,
        dampingFrequency: AUValue = 6_000.0,
        equalizerFrequency1: AUValue = 315.0,
        equalizerLevel1: AUValue = 0.0,
        equalizerFrequency2: AUValue = 1_500.0,
        equalizerLevel2: AUValue = 0.0,
        dryWetMix: AUValue = 1.0
        ) 
```

#### Parameters

  - input: Input node to process
  - predelay: Delay in ms before reverberation begins.
  - crossoverFrequency: Crossover frequency separating low and middle frequencies (Hz).
  - lowReleaseTime: Time (in seconds) to decay 60db in low-frequency band.
  - midReleaseTime: Time (in seconds) to decay 60db in mid-frequency band.
  - dampingFrequency: Frequency (Hz) at which the high-frequency T60 is half the middle-band's T60.
  - equalizerFrequency1: Center frequency of second-order Regalia Mitra peaking equalizer section 1.
  - equalizerLevel1: Peak level in dB of second-order Regalia-Mitra peaking equalizer section 1
  - equalizerFrequency2: Center frequency of second-order Regalia Mitra peaking equalizer section 2.
  - equalizerLevel2: Peak level in dB of second-order Regalia-Mitra peaking equalizer section 2
  - dryWetMix: 0 = all dry, 1 = all wet

## Properties

### `ComponentDescription`

Unique four-letter identifier "zita"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `predelayDef`

Specification details for predelay

``` swift
public static let predelayDef 
```

### `predelay`

Delay in ms before reverberation begins.

``` swift
@Parameter public var predelay: AUValue
```

### `crossoverFrequencyDef`

Specification details for crossoverFrequency

``` swift
public static let crossoverFrequencyDef 
```

### `crossoverFrequency`

Crossover frequency separating low and middle frequencies (Hz).

``` swift
@Parameter public var crossoverFrequency: AUValue
```

### `lowReleaseTimeDef`

Specification details for lowReleaseTime

``` swift
public static let lowReleaseTimeDef 
```

### `lowReleaseTime`

Time (in seconds) to decay 60db in low-frequency band.

``` swift
@Parameter public var lowReleaseTime: AUValue
```

### `midReleaseTimeDef`

Specification details for midReleaseTime

``` swift
public static let midReleaseTimeDef 
```

### `midReleaseTime`

Time (in seconds) to decay 60db in mid-frequency band.

``` swift
@Parameter public var midReleaseTime: AUValue
```

### `dampingFrequencyDef`

Specification details for dampingFrequency

``` swift
public static let dampingFrequencyDef 
```

### `dampingFrequency`

Frequency (Hz) at which the high-frequency T60 is half the middle-band's T60.

``` swift
@Parameter public var dampingFrequency: AUValue
```

### `equalizerFrequency1Def`

Specification details for equalizerFrequency1

``` swift
public static let equalizerFrequency1Def 
```

### `equalizerFrequency1`

Center frequency of second-order Regalia Mitra peaking equalizer section 1.

``` swift
@Parameter public var equalizerFrequency1: AUValue
```

### `equalizerLevel1Def`

Specification details for equalizerLevel1

``` swift
public static let equalizerLevel1Def 
```

### `equalizerLevel1`

Peak level in dB of second-order Regalia-Mitra peaking equalizer section 1

``` swift
@Parameter public var equalizerLevel1: AUValue
```

### `equalizerFrequency2Def`

Specification details for equalizerFrequency2

``` swift
public static let equalizerFrequency2Def 
```

### `equalizerFrequency2`

Center frequency of second-order Regalia Mitra peaking equalizer section 2.

``` swift
@Parameter public var equalizerFrequency2: AUValue
```

### `equalizerLevel2Def`

Specification details for equalizerLevel2

``` swift
public static let equalizerLevel2Def 
```

### `equalizerLevel2`

Peak level in dB of second-order Regalia-Mitra peaking equalizer section 2

``` swift
@Parameter public var equalizerLevel2: AUValue
```

### `dryWetMixDef`

Specification details for dryWetMix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

0 = all dry, 1 = all wet

``` swift
@Parameter public var dryWetMix: AUValue
```
