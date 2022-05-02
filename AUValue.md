# Extensions on AUValue

## Methods

### `normalized(from:taper:)`

Return a value on \[minimum, maximum\] to a \[0, 1\] range, according to a taper

``` swift
public func normalized(from range: ClosedRange<AUValue>, taper: AUValue = 1) -> AUValue 
```

#### Parameters

  - to: Source range (cannot include zero if taper is not positive)
  - taper: Must be a positive number, taper = 1 is linear

### `denormalized(to:taper:)`

Return a value on \[0, 1\] to a \[minimum, maximum\] range, according to a taper

``` swift
public func denormalized(to range: ClosedRange<AUValue>, taper: AUValue = 1) -> AUValue 
```

#### Parameters

  - to: Target range (cannot contain zero if taper is not positive)
  - taper: For taper \> 0, there is an algebraic curve, taper = 1 is linear, and taper \< 0 is exponential

### `midiNoteToFrequency(_:)`

Calculate frequency from a floating point MIDI Note Number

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

### `toAUValue()`

Convert to AUValue

``` swift
public func toAUValue() -> AUValue 
```

#### Returns

Value of type AUValue
