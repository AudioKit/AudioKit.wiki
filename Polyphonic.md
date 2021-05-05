# Polyphonic

Protocol for responding to play and stop of MIDI notes

``` swift
public protocol Polyphonic 
```

## Requirements

### play(noteNumber:​velocity:​frequency:​channel:​)

Play a sound corresponding to a MIDI note

``` swift
func play(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, frequency: AUValue, channel: MIDIChannel)
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - frequency: Play this frequency
  - channel: MIDI Channel

### play(noteNumber:​velocity:​channel:​)

Play a sound corresponding to a MIDI note

``` swift
func play(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel)
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel

### stop(noteNumber:​channel:​)

Stop a sound corresponding to a MIDI note

``` swift
func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel)
```

#### Parameters

  - noteNumber: MIDI Note Number
  - channel: MIDI Channel
