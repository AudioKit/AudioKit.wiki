# AppleSampler

Sampler audio generation.

``` swift
open class AppleSampler: Node 
```

1.  init the audio unit like this: var sampler = AppleSampler()
2.  load a sound a file: sampler.loadWav("path/to/your/sound/file/in/app/bundle") (without wav extension)
3.  connect to the engine: engine.output = sampler
4.  start the engine engine.start()

## Inheritance

[`Node`](./Node)

## Initializers

### `init(file:)`

Initialize the sampler node

``` swift
public init(file: String? = nil) 
```

## Properties

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AUAudioUnit?
```

### `audioFiles`

Audio files to use in the sampler

``` swift
public var audioFiles: [AVAudioFile] 
```

### `samplerUnit`

Sampler AV Audio Unit

``` swift
public var samplerUnit 
```

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `tuning`

Tuning amount in semitones, from -24.0 to 24.0, Default:​ 0.0
Doesn't transpose by playing another note (and the according zone and layer)
but bends the sound up and down like tuning.

``` swift
public var tuning: AUValue 
```

### `amplitude`

Output Amplitude. Range:​ -90.0 -\> +12 db, Default:​ 0 db

``` swift
public var amplitude: AUValue = 0 
```

### `volume`

Normalized Output Volume. Range:​ 0 -\> 1, Default:​ 1

``` swift
public var volume: AUValue = 1 
```

### `pan`

Pan. Range:​ -1 -\> 1, Default:​ 0

``` swift
public var pan: AUValue = 0 
```

## Methods

### `loadWav(_:in:)`

Load a wav file

``` swift
public func loadWav(_ file: String, in bundle: Bundle = .main) throws 
```

#### Parameters

  - file: Name of the file without an extension (assumed to be accessible from the bundle)
  - bundle: The bundle from which to load the file. Defaults to main bundle.

### `loadEXS24(_:)`

Load an EXS24 sample data file

``` swift
public func loadEXS24(_ file: String) throws 
```

#### Parameters

  - file: Name of the EXS24 file without the .exs extension

### `loadAUPreset(_:)`

Load an AUPreset file

``` swift
public func loadAUPreset(_ file: String) throws 
```

#### Parameters

  - file: Name of the AUPreset file without the .aupreset extension

### `loadAudioFile(_:)`

Load an AVAudioFile

``` swift
public func loadAudioFile(_ file: AVAudioFile) throws 
```

#### Parameters

  - file: an AVAudioFile

### `loadAudioFiles(_:)`

Load an array of AVAudioFiles

``` swift
public func loadAudioFiles(_ files: [AVAudioFile] ) throws 
```

If a file name ends with a note name (ex: "violinC3.wav")
The file will be set to this note
Handy to set multi-sampled instruments or a drum kit...

#### Parameters

  - files: An array of AVAudioFiles

### `loadPath(_:)`

Load a file path. The sampler can be configured by loading
instruments from different types of files such as an aupreset,
an EXS24 instrument, a single audio file, or an array of audio files.

``` swift
public func loadPath(_ filePath: String) throws 
```

#### Parameters

  - filePath: Name of the file with the extension

### `play(noteNumber:velocity:channel:)`

Play a MIDI Note or trigger a sample

``` swift
open func play(noteNumber: MIDINoteNumber = 60,
                   velocity: MIDIVelocity = 127,
                   channel: MIDIChannel = 0) 
```

NB: when using an audio file, noteNumber 60 will play back the file at normal
speed, 72 will play back at double speed (1 octave higher), 48 will play back at
half speed (1 octave lower) and so on

#### Parameters

  - noteNumber: MIDI Note Number to play
  - velocity: MIDI Velocity
  - channel: MIDI Channel

### `stop(noteNumber:channel:)`

Stop a MIDI Note

``` swift
open func stop(noteNumber: MIDINoteNumber = 60, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number to stop
  - channel: MIDI Channel

### `loadSoundFont(_:preset:bank:in:)`

Load a Bank from a SoundFont SF2 sample data file or a DLS file

``` swift
public func loadSoundFont(_ file: String, preset: Int, bank: Int, in bundle: Bundle = .main) throws 
```

#### Parameters

  - file: Name of the SoundFont SF2 or the DLS file without the .sf2 / .dls extension
  - preset: Number of the program to use
  - bank: Number of the bank to use
  - bundle: The bundle from which to load the file. Defaults to main bundle.

### `loadMelodicSoundFont(_:preset:in:)`

Load a Melodic SoundFont SF2 sample data file or a DLS file

``` swift
public func loadMelodicSoundFont(_ file: String, preset: Int, in bundle: Bundle = .main) throws 
```

#### Parameters

  - file: Name of the SoundFont SF2 or the DLS file without the .sf2 / .dls extension
  - preset: Number of the program to use
  - bundle: The bundle from which to load the file. Defaults to main bundle.

### `loadPercussiveSoundFont(_:preset:in:)`

Load a Percussive SoundFont SF2 sample data file or a DLS file

``` swift
public func loadPercussiveSoundFont(_ file: String, preset: Int = 0, in bundle: Bundle = .main) throws 
```

#### Parameters

  - file: Name of the SoundFont SF2 or the DLS file without the .sf2 / .dls extension
  - preset: Number of the program to use
  - bundle: The bundle from which to load the file. Defaults to main bundle.

### `setPitchbend(amount:channel:)`

Set the pitch bend amount

``` swift
public func setPitchbend(amount: MIDIWord, channel: MIDIChannel) 
```

#### Parameters

  - amount: Value of the pitch bend
  - channel: MIDI Channel ot apply the bend to

### `resetSampler()`

Reset the internal sampler

``` swift
public func resetSampler() 
```
