# SynthAudioUnit

Synth Audio Unit - should be converted to an InternalAU

``` swift
public class SynthAudioUnit: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Methods

### `createDSP()`

Create the synth DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

DSP Reference

### `playNote(noteNumber:velocity:frequency:)`

Play a note

``` swift
public func playNote(noteNumber: MIDINoteNumber,
                         velocity: MIDIVelocity,
                         frequency: Float) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - frequency: Frequency

### `stopNote(noteNumber:immediate:)`

Stop a note

``` swift
public func stopNote(noteNumber: MIDINoteNumber, immediate: Bool) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - immediate: Stop and allow to release or stop immediately

### `sustainPedal(down:)`

Set the sustain pedal position

``` swift
public func sustainPedal(down: Bool) 
```

#### Parameters

  - down: True for pedal activation
