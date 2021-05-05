# Phaser

This is a stereo phaser, generated from Faust code taken from the Guitarix project.

``` swift
public class Phaser: Node, AudioUnitContainer, Toggleable 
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

### `init(_:notchMinimumFrequency:notchMaximumFrequency:notchWidth:notchFrequency:vibratoMode:depth:feedback:inverted:lfoBPM:)`

Initialize this phaser node

``` swift
public init(
        _ input: Node,
        notchMinimumFrequency: AUValue = 100,
        notchMaximumFrequency: AUValue = 800,
        notchWidth: AUValue = 1_000,
        notchFrequency: AUValue = 1.5,
        vibratoMode: AUValue = 1,
        depth: AUValue = 1,
        feedback: AUValue = 0,
        inverted: AUValue = 0,
        lfoBPM: AUValue = 30
        ) 
```

#### Parameters

  - input: Input node to process
  - notchMinimumFrequency: Notch Minimum Frequency
  - notchMaximumFrequency: Notch Maximum Frequency
  - notchWidth: Between 10 and 5000
  - notchFrequency: Between 1.1 and 4
  - vibratoMode: Direct or Vibrato (default)
  - depth: Between 0 and 1
  - feedback: Between 0 and 1
  - inverted: 1 or 0
  - lfoBPM: Between 24 and 360

## Properties

### `ComponentDescription`

Unique four-letter identifier "phas"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `notchMinimumFrequencyDef`

Specification details for notchMinimumFrequency

``` swift
public static let notchMinimumFrequencyDef 
```

### `notchMinimumFrequency`

Notch Minimum Frequency

``` swift
@Parameter public var notchMinimumFrequency: AUValue
```

### `notchMaximumFrequencyDef`

Specification details for notchMaximumFrequency

``` swift
public static let notchMaximumFrequencyDef 
```

### `notchMaximumFrequency`

Notch Maximum Frequency

``` swift
@Parameter public var notchMaximumFrequency: AUValue
```

### `notchWidthDef`

Specification details for notchWidth

``` swift
public static let notchWidthDef 
```

### `notchWidth`

Between 10 and 5000

``` swift
@Parameter public var notchWidth: AUValue
```

### `notchFrequencyDef`

Specification details for notchFrequency

``` swift
public static let notchFrequencyDef 
```

### `notchFrequency`

Between 1.1 and 4

``` swift
@Parameter public var notchFrequency: AUValue
```

### `vibratoModeDef`

Specification details for vibratoMode

``` swift
public static let vibratoModeDef 
```

### `vibratoMode`

Direct or Vibrato (default)

``` swift
@Parameter public var vibratoMode: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Between 0 and 1

``` swift
@Parameter public var depth: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Between 0 and 1

``` swift
@Parameter public var feedback: AUValue
```

### `invertedDef`

Specification details for inverted

``` swift
public static let invertedDef 
```

### `inverted`

1 or 0

``` swift
@Parameter public var inverted: AUValue
```

### `lfoBPMDef`

Specification details for lfoBPM

``` swift
public static let lfoBPMDef 
```

### `lfoBPM`

Between 24 and 360

``` swift
@Parameter public var lfoBPM: AUValue
```
