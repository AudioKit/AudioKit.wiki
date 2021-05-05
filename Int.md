# Extensions on Int

## Methods

### `midiNoteToFrequency(_:)`

Calculate frequency from a MIDI Note Number

``` swift
public func midiNoteToFrequency(_ aRef: AUValue = 440.0) -> AUValue 
```

#### Parameters

  - aRef: Reference frequency of A Note (Default: 440Hz)

### `frequencyToMIDINote(_:)`

Calculate MIDI Note Number from a frequency in Hz

``` swift
public func frequencyToMIDINote(_ aRef: AUValue = 440.0) -> AUValue 
```

#### Parameters

  - aRef: Reference frequency of A Note (Default: 440Hz)

### `mapped(from:to:)`

Map the value to a new range
Return a value on \[from.lowerBound,from.upperBound\] to a \[to.lowerBound, to.upperBound\] range

``` swift
public func mapped(from source: ClosedRange<Int>, to target: ClosedRange<CGFloat> = 0...1.0) -> CGFloat 
```

#### Parameters

  - from source: Current range
  - to target: Desired range (Default: 0...1.0)
