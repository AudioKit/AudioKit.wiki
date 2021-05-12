# Phaser

This is a stereo phaser, generated from Faust code taken from the Guitarix project.

``` swift
public class Phaser: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:notchMinimumFrequency:notchMaximumFrequency:notchWidth:notchFrequency:vibratoMode:depth:feedback:inverted:lfoBPM:)`

Initialize this phaser node

``` swift
public init(
        _ input: Node,
        notchMinimumFrequency: AUValue = notchMinimumFrequencyDef.defaultValue,
        notchMaximumFrequency: AUValue = notchMaximumFrequencyDef.defaultValue,
        notchWidth: AUValue = notchWidthDef.defaultValue,
        notchFrequency: AUValue = notchFrequencyDef.defaultValue,
        vibratoMode: AUValue = vibratoModeDef.defaultValue,
        depth: AUValue = depthDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue,
        inverted: AUValue = invertedDef.defaultValue,
        lfoBPM: AUValue = lfoBPMDef.defaultValue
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

### `notchMinimumFrequencyDef`

Specification details for notchMinimumFrequency

``` swift
public static let notchMinimumFrequencyDef 
```

### `notchMinimumFrequency`

Notch Minimum Frequency

``` swift
@Parameter(notchMinimumFrequencyDef) public var notchMinimumFrequency: AUValue
```

### `notchMaximumFrequencyDef`

Specification details for notchMaximumFrequency

``` swift
public static let notchMaximumFrequencyDef 
```

### `notchMaximumFrequency`

Notch Maximum Frequency

``` swift
@Parameter(notchMaximumFrequencyDef) public var notchMaximumFrequency: AUValue
```

### `notchWidthDef`

Specification details for notchWidth

``` swift
public static let notchWidthDef 
```

### `notchWidth`

Between 10 and 5000

``` swift
@Parameter(notchWidthDef) public var notchWidth: AUValue
```

### `notchFrequencyDef`

Specification details for notchFrequency

``` swift
public static let notchFrequencyDef 
```

### `notchFrequency`

Between 1.1 and 4

``` swift
@Parameter(notchFrequencyDef) public var notchFrequency: AUValue
```

### `vibratoModeDef`

Specification details for vibratoMode

``` swift
public static let vibratoModeDef 
```

### `vibratoMode`

Direct or Vibrato (default)

``` swift
@Parameter(vibratoModeDef) public var vibratoMode: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Between 0 and 1

``` swift
@Parameter(depthDef) public var depth: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Between 0 and 1

``` swift
@Parameter(feedbackDef) public var feedback: AUValue
```

### `invertedDef`

Specification details for inverted

``` swift
public static let invertedDef 
```

### `inverted`

1 or 0

``` swift
@Parameter(invertedDef) public var inverted: AUValue
```

### `lfoBPMDef`

Specification details for lfoBPM

``` swift
public static let lfoBPMDef 
```

### `lfoBPM`

Between 24 and 360

``` swift
@Parameter(lfoBPMDef) public var lfoBPM: AUValue
```
