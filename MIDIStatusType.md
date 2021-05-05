# MIDIStatusType

Potential MIDI Status messages

``` swift
public enum MIDIStatusType: Int 
```

  - NoteOff:
    something resembling a keyboard key release

  - NoteOn:
    triggered when a new note is created, or a keyboard key press

  - PolyphonicAftertouch:
    rare MIDI control on controllers in which every key has separate touch sensing

  - ControllerChange:
    wide range of control types including volume, expression, modulation
    and a host of unnamed controllers with numbers

  - ProgramChange:
    messages are associated with changing the basic character of the sound preset

  - ChannelAftertouch:
    single aftertouch for all notes on a given channel (most common aftertouch type in keyboards)

  - PitchWheel:
    common keyboard control that allow for a pitch to be bent up or down a given number of semitones

## Inheritance

`Int`

## Enumeration Cases

### `noteOff`

Note off is something resembling a keyboard key release

``` swift
case noteOff = 8
```

### `noteOn`

Note on is triggered when a new note is created, or a keyboard key press

``` swift
case noteOn = 9
```

### `polyphonicAftertouch`

Polyphonic aftertouch is a rare MIDI control on controllers in which
every key has separate touch sensing

``` swift
case polyphonicAftertouch = 10
```

### `controllerChange`

Controller changes represent a wide range of control types including volume,
expression, modulation and a host of unnamed controllers with numbers

``` swift
case controllerChange = 11
```

### `programChange`

Program change messages are associated with changing the basic character of the sound preset

``` swift
case programChange = 12
```

### `channelAftertouch`

A single aftertouch for all notes on a given channel
(most common aftertouch type in keyboards)

``` swift
case channelAftertouch = 13
```

### `pitchWheel`

A pitch wheel is a common keyboard control that allow for a pitch to be
bent up or down a given number of semitones

``` swift
case pitchWheel = 14
```

## Properties

### `length`

Length of status in bytes

``` swift
public var length: Int 
```

### `description`

Printable string

``` swift
public var description: String 
```

## Methods

### `from(byte:)`

Status type from a byte

``` swift
public static func from(byte: MIDIByte) -> MIDIStatusType? 
```

#### Parameters

  - byte: MIDI Status byte

#### Returns

MIDI Status Type
