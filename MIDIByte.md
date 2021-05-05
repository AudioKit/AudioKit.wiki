# Extensions on MIDIByte

## Properties

### `lowBit`

\[Recommendation\] - half of a byte is called a nibble.
It's not called the lowBit and highBit.
It's confusing to refer to these as highBit and lowBit because
it sounds like your are referring to the highest bit and the lowest bit
This limits the range to be from 0 to 16

``` swift
public var lowBit: MIDIByte 
```

### `highBit`

High Bit

``` swift
public var highBit: MIDIByte 
```

### `hex`

Value as traditional hex string

``` swift
public var hex: String 
```

## Methods

### `midiNoteToFrequency(_:)`

Calculate frequency from a MIDI Note Number

``` swift
public func midiNoteToFrequency(_ aRef: AUValue = 440.0) -> AUValue 
```

#### Parameters

  - aRef: Reference frequency of A Note (Default: 440Hz)
