# SamplerAudioUnit

Sampler's Audio Unit - not yet converted to an internal AU

``` swift
public class SamplerAudioUnit: AudioUnitBase 
```

## Inheritance

[`AudioUnitBase`](./AudioUnitBase)

## Properties

### `canProcessInPlace`

This unit can process in place

``` swift
public override var canProcessInPlace: Bool 
```

## Methods

### `createDSP()`

Create Sampler DSP

``` swift
public override func createDSP() -> DSPRef 
```

#### Returns

Reference to Sampler DSP Object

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

### `loadSampleData(from:)`

Load sample data from sample descriptor

``` swift
public func loadSampleData(from sampleDataDescriptor: SampleDataDescriptor) 
```

#### Parameters

  - sampleDataDescriptor: Sample descriptor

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

### `setNoteFrequency(noteNumber:noteFrequency:)`

Assign a note number to a particular frequency

``` swift
public func setNoteFrequency(noteNumber: Int32, noteFrequency: Float) 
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

### `playNote(noteNumber:velocity:)`

Play the sampler

``` swift
public func playNote(noteNumber: MIDINoteNumber, velocity: MIDIVelocity) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: Velocity of the note
  - channel: MIDI Channel

### `stopNote(noteNumber:immediate:)`

Stop the sampler playback of a specific note

``` swift
public func stopNote(noteNumber: MIDINoteNumber, immediate: Bool) 
```

#### Parameters

  - noteNumber: MIDI Note number

### `sustainPedal(down:)`

Activate the sustain pedal

``` swift
public func sustainPedal(down: Bool) 
```

#### Parameters

  - pedalDown: Wether the pedal is down (activated)
