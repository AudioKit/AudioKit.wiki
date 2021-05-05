# MIDIHelper

Helper functions for MIDI

``` swift
public class MIDIHelper 
```

## Methods

### `convertTo16Bit(msb:lsb:)`

Convert MIDI Bytes to 16 bit

``` swift
static public func convertTo16Bit(msb: MIDIByte, lsb: MIDIByte) -> UInt16 
```

#### Parameters

  - msb: Most significant bit
  - lsb: Least significant bit

#### Returns

16 bit integer

### `convertTo32Bit(msb:data1:data2:lsb:)`

Convert MIDI Bytes to 32 bit

``` swift
static public func convertTo32Bit(msb: MIDIByte, data1: MIDIByte, data2: MIDIByte, lsb: MIDIByte) -> UInt32 
```

#### Parameters

  - msb: Most significant bit
  - data1: First data byte
  - data2: Second data byte
  - lsb: Least significant bit

#### Returns

32 bit integer

### `convertToString(bytes:)`

Convert bytes to string

``` swift
static public func convertToString(bytes: [MIDIByte]) -> String 
```

#### Parameters

  - bytes: MIDI Bytes

#### Returns

Printable string

### `convertToASCII(bytes:)`

Convert bytes to ASCII String

``` swift
static public func convertToASCII(bytes: [MIDIByte]) -> String? 
```

#### Parameters

  - bytes: MIDI Bytes

#### Returns

Printable string in UTF8 format
