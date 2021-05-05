# Synth

Synth

``` swift
public class Synth: PolyphonicNode, AudioUnitContainer 
```

## Inheritance

[`PolyphonicNode`](./PolyphonicNode), [`AudioUnitContainer`](./AudioUnitContainer)

## Nested Type Aliases

### `AudioUnitType`

Type of audio unit for this node

``` swift
public typealias AudioUnitType = SynthAudioUnit
```

## Initializers

### `init(masterVolume:pitchBend:vibratoDepth:filterCutoff:filterStrength:filterResonance:attackDuration:decayDuration:sustainLevel:releaseDuration:filterEnable:filterAttackDuration:filterDecayDuration:filterSustainLevel:filterReleaseDuration:)`

Initialize this synth node

``` swift
public init(
        masterVolume: AUValue = 1.0,
        pitchBend: AUValue = 0.0,
        vibratoDepth: AUValue = 0.0,
        filterCutoff: AUValue = 4.0,
        filterStrength: AUValue = 20.0,
        filterResonance: AUValue = 0.0,
        attackDuration: AUValue = 0.0,
        decayDuration: AUValue = 0.0,
        sustainLevel: AUValue = 1.0,
        releaseDuration: AUValue = 0.0,
        filterEnable: Bool = false,
        filterAttackDuration: AUValue = 0.0,
        filterDecayDuration: AUValue = 0.0,
        filterSustainLevel: AUValue = 1.0,
        filterReleaseDuration: AUValue = 0.0
    ) 
```

#### Parameters

  - masterVolume: 0.0 - 1.0
  - pitchBend: semitones, signed
  - vibratoDepth: semitones, typically less than 1.0
  - filterCutoff: relative to sample playback pitch, 1.0 = fundamental, 2.0 = 2nd harmonic etc
  - filterStrength: same units as filterCutoff; amount filter EG adds to filterCutoff
  - filterResonance: dB, -20.0 - 20.0
  - attackDuration: seconds, 0.0 - 10.0
  - decayDuration: seconds, 0.0 - 10.0
  - sustainLevel: 0.0 - 1.0
  - releaseDuration: seconds, 0.0 - 10.0
  - filterEnable: true to enable per-voice filters
  - filterAttackDuration: seconds, 0.0 - 10.0
  - filterDecayDuration: seconds, 0.0 - 10.0
  - filterSustainLevel: 0.0 - 1.0
  - filterReleaseDuration: seconds, 0.0 - 10.0

## Properties

### `ComponentDescription`

Four letter unique description "snth""

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `masterVolume`

Master volume (fraction)

``` swift
open var masterVolume: AUValue = 1.0 
```

### `pitchBend`

Pitch offset (semitones)

``` swift
open var pitchBend: AUValue = 0.0 
```

### `vibratoDepth`

Vibrato amount (semitones)

``` swift
open var vibratoDepth: AUValue = 1.0 
```

### `filterCutoff`

Filter cutoff (harmonic ratio)

``` swift
open var filterCutoff: AUValue = 4.0 
```

### `filterStrength`

Filter EG strength (harmonic ratio)

``` swift
open var filterStrength: AUValue = 20.0 
```

### `filterResonance`

Filter resonance (dB)

``` swift
open var filterResonance: AUValue = 0.0 
```

### `attackDuration`

Amplitude attack duration (seconds)

``` swift
open var attackDuration: AUValue = 0.0 
```

### `decayDuration`

Amplitude Decay duration (seconds)

``` swift
open var decayDuration: AUValue = 0.0 
```

### `sustainLevel`

Amplitude sustain level (fraction)

``` swift
open var sustainLevel: AUValue = 1.0 
```

### `releaseDuration`

Amplitude Release duration (seconds)

``` swift
open var releaseDuration: AUValue = 0.0 
```

### `filterAttackDuration`

Filter attack duration (seconds)

``` swift
open var filterAttackDuration: AUValue = 0.0 
```

### `filterDecayDuration`

Filter Decay duration (seconds)

``` swift
open var filterDecayDuration: AUValue = 0.0 
```

### `filterSustainLevel`

Filter sustain level (fraction)

``` swift
open var filterSustainLevel: AUValue = 1.0 
```

### `filterReleaseDuration`

Filter Release duration (seconds)

``` swift
open var filterReleaseDuration: AUValue = 0.0 
```

## Methods

### `play(noteNumber:velocity:frequency:channel:)`

Play a note on the synth

``` swift
public override func play(noteNumber: MIDINoteNumber,
                              velocity: MIDIVelocity,
                              frequency: AUValue,
                              channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - frequency: Frequency in Hertz
  - channel: MIDI Channel

### `stop(noteNumber:channel:)`

Stop a note

``` swift
public override func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - channel: MIDI Channel

### `silence(noteNumber:)`

Stop and immediately silence a note (regardless of release duration)

``` swift
public func silence(noteNumber: MIDINoteNumber) 
```

#### Parameters

  - noteNumber: MIDI Note Number

### `sustainPedal(pedalDown:)`

Set the sustain pedal position

``` swift
public func sustainPedal(pedalDown: Bool) 
```

#### Parameters

  - pedalDown: Is the pedal down?
