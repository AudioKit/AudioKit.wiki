# Phaser

This is a stereo phaser, generated from Faust code taken from the Guitarix project.

``` swift
public class Phaser: Node, AudioUnitContainer, Tappable, Toggleable
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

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
public init(_ input: Node, notchMinimumFrequency: AUValue = 100, notchMaximumFrequency: AUValue = 800, notchWidth: AUValue = 1_000, notchFrequency: AUValue = 1.5, vibratoMode: AUValue = 1, depth: AUValue = 1, feedback: AUValue = 0, inverted: AUValue = 0, lfoBPM: AUValue = 30)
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
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `notchMinimumFrequencyDef`

Specification details for notchMinimumFrequency

``` swift
let notchMinimumFrequencyDef
```

### `notchMinimumFrequency`

Notch Minimum Frequency

``` swift
var notchMinimumFrequency: AUValue
```

### `notchMaximumFrequencyDef`

Specification details for notchMaximumFrequency

``` swift
let notchMaximumFrequencyDef
```

### `notchMaximumFrequency`

Notch Maximum Frequency

``` swift
var notchMaximumFrequency: AUValue
```

### `notchWidthDef`

Specification details for notchWidth

``` swift
let notchWidthDef
```

### `notchWidth`

Between 10 and 5000

``` swift
var notchWidth: AUValue
```

### `notchFrequencyDef`

Specification details for notchFrequency

``` swift
let notchFrequencyDef
```

### `notchFrequency`

Between 1.1 and 4

``` swift
var notchFrequency: AUValue
```

### `vibratoModeDef`

Specification details for vibratoMode

``` swift
let vibratoModeDef
```

### `vibratoMode`

Direct or Vibrato (default)

``` swift
var vibratoMode: AUValue
```

### `depthDef`

Specification details for depth

``` swift
let depthDef
```

### `depth`

Between 0 and 1

``` swift
var depth: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
let feedbackDef
```

### `feedback`

Between 0 and 1

``` swift
var feedback: AUValue
```

### `invertedDef`

Specification details for inverted

``` swift
let invertedDef
```

### `inverted`

1 or 0

``` swift
var inverted: AUValue
```

### `lfoBPMDef`

Specification details for lfoBPM

``` swift
let lfoBPMDef
```

### `lfoBPM`

Between 24 and 360

``` swift
var lfoBPM: AUValue
```
