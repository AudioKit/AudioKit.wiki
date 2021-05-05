# Sampler

Sampler

``` swift
public class Sampler: PolyphonicNode, AudioUnitContainer 
```

## Inheritance

[`PolyphonicNode`](./PolyphonicNode), [`AudioUnitContainer`](./AudioUnitContainer)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = SamplerAudioUnit
```

### `FileWithSampleDescriptor`

A type to hold file with its sample descriptor

``` swift
public typealias FileWithSampleDescriptor = (sampleDescriptor: SampleDescriptor, file: AVAudioFile)
```

## Initializers

### `init()`

Initialize without any descriptors

``` swift
public init() 
```

### `init(sampleDescriptor:file:)`

Initialize this sampler node for one file. There are many parameters, change them after initialization

``` swift
public convenience init(sampleDescriptor: SampleDescriptor, file: AVAudioFile) 
```

#### Parameters

  - sampleDescriptor: File describing how the audio file should be used
  - file: Audio file to use for sample

### `init(filesWithSampleDescriptors:)`

Initialize this sampler node with many files. There are many parameters, change them after initialization

``` swift
public convenience init(filesWithSampleDescriptors: [FileWithSampleDescriptor]) 
```

#### Parameters

  - filesWSampleDescriptors: An array of sample descriptors and files

### `init(sfzURL:)`

Initialize this sampler node with an SFZ style file. There are many parameters, change them after initialization

``` swift
public convenience init(sfzURL: URL) 
```

#### Parameters

  - sfzURL: URL of the SFZ sound font file

### `init(sfzPath:sfzFileName:)`

Initialize this sampler node with SFZ path and file name. There are many parameters, change them after initialization

``` swift
public convenience init(sfzPath: String, sfzFileName: String) 
```

#### Parameters

  - sfzPath: Path to SFZ file
  - sfzFileName: Name of SFZ file

## Properties

### `ComponentDescription`

Unique four-letter identifier "samp"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public var internalAU: AudioUnitType?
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
open var vibratoDepth: AUValue = 0.0 
```

### `vibratoFrequency`

Vibrato speed (hz)

``` swift
open var vibratoFrequency: AUValue = 5.0 
```

### `voiceVibratoDepth`

Voice Vibrato amount (semitones)

``` swift
open var voiceVibratoDepth: AUValue = 0.0 
```

### `voiceVibratoFrequency`

VoiceVibrato speed (hz)

``` swift
open var voiceVibratoFrequency: AUValue = 5.0 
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

### `glideRate`

Glide rate (seconds per octave)

``` swift
open var glideRate: AUValue = 0.0 
```

### `attackDuration`

Amplitude attack duration (seconds)

``` swift
open var attackDuration: AUValue = 0.0 
```

### `holdDuration`

Amplitude hold duration (seconds)

``` swift
open var holdDuration: AUValue = 0.0 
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

### `releaseHoldDuration`

Amplitude Release Hold duration (seconds)

``` swift
open var releaseHoldDuration: AUValue = 0.0 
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

### `pitchAttackDuration`

Pitch attack duration (seconds)

``` swift
open var pitchAttackDuration: AUValue = 0.0 
```

### `pitchDecayDuration`

Pitch Decay duration (seconds)

``` swift
open var pitchDecayDuration: AUValue = 0.0 
```

### `pitchSustainLevel`

Pitch sustain level (fraction)

``` swift
open var pitchSustainLevel: AUValue = 1.0 
```

### `pitchReleaseDuration`

Pitch Release duration (seconds)

``` swift
open var pitchReleaseDuration: AUValue = 0.0 
```

### `pitchADSRSemitones`

Pitch EG Amount duration (semitones)

``` swift
open var pitchADSRSemitones: AUValue = 0.0 
```

### `restartVoiceLFO`

Voice LFO restart (boolean, 0.0 for false or 1.0 for true) - resets the phase of each voice lfo on keydown

``` swift
public var restartVoiceLFO: Bool = false 
```

### `filterEnable`

Filter Enable (boolean, 0.0 for false or 1.0 for true)

``` swift
open var filterEnable: Bool = false 
```

### `loopThruRelease`

Loop Thru Release (boolean, 0.0 for false or 1.0 for true)

``` swift
open var loopThruRelease: Bool = false 
```

### `isMonophonic`

isMonophonic (boolean, 0.0 for false or 1.0 for true)

``` swift
open var isMonophonic: Bool = false 
```

### `isLegato`

isLegato (boolean, 0.0 for false or 1.0 for true)

``` swift
open var isLegato: Bool = false 
```

### `keyTrackingFraction`

keyTrackingFraction (-2.0 to +2.0, normal range 0.0 to 1.0)

``` swift
open var keyTrackingFraction: AUValue = 1.0 
```

### `filterEnvelopeVelocityScaling`

filterEnvelopeVelocityScaling (fraction 0.0 to 1.0)

``` swift
open var filterEnvelopeVelocityScaling: AUValue = 0.0 
```

## Methods

### `loadSFZ(url:)`

Load an SFZ at the given location

``` swift
public func loadSFZ(url: URL) 
```

Parameters:

  - url: File url to the SFZ file

### `stopAllVoices()`

Stop all voices

``` swift
public func stopAllVoices() 
```

### `restartVoices()`

Restart voices

``` swift
public func restartVoices() 
```

### `loadRawSampleData(from:)`

Load data from sample descriptor

``` swift
public func loadRawSampleData(from sampleDataDescriptor: SampleDataDescriptor) 
```

#### Parameters

  - sampleDataDescriptor: Sample descriptor information

### `loadCompressedSampleFile(from:)`

Load data from compressed file

``` swift
public func loadCompressedSampleFile(from sampleFileDescriptor: SampleFileDescriptor) 
```

#### Parameters

  - sampleFileDescriptor: Sample descriptor information

### `unloadAllSamples()`

Unload all the samples from memory

``` swift
public func unloadAllSamples() 
```

### `setNoteFrequency(noteNumber:frequency:)`

Assign a note number to a particular frequency

``` swift
public func setNoteFrequency(noteNumber: MIDINoteNumber, frequency: AUValue) 
```

#### Parameters

  - noteNumber: MIDI Note number
  - frequency: Frequency in Hertz

### `buildSimpleKeyMap()`

Create a simple key map

``` swift
public func buildSimpleKeyMap() 
```

### `buildKeyMap()`

Build key map

``` swift
public func buildKeyMap() 
```

### `setLoop(thruRelease:)`

Set Loop

``` swift
public func setLoop(thruRelease: Bool) 
```

#### Parameters

  - thruRelease: Wether or not to loop before or after the release

### `play(noteNumber:velocity:channel:)`

Play the sampler

``` swift
public override func play(noteNumber: MIDINoteNumber,
                              velocity: MIDIVelocity,
                              channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: Velocity of the note
  - channel: MIDI Channel

### `stop(noteNumber:channel:)`

Stop the sampler playback of a specific note

``` swift
public override func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note number

### `silence(noteNumber:)`

Stop and immediately silence a note

``` swift
public func silence(noteNumber: MIDINoteNumber) 
```

#### Parameters

  - noteNumber: MIDI note number

### `sustainPedal(pedalDown:)`

Activate the sustain pedal

``` swift
public func sustainPedal(pedalDown: Bool) 
```

#### Parameters

  - pedalDown: Wether the pedal is down (activated)
