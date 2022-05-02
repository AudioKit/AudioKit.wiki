# AppleSequencer

Sequencer based on tried-and-true CoreAudio/MIDI Sequencing

``` swift
open class AppleSequencer: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init()`

Sequencer Initialization

``` swift
override public init() 
```

### `init(filename:)`

Initialize the sequence with a MIDI file

``` swift
public convenience init(filename: String) 
```

#### Parameters

  - filename: Location of the MIDI File

### `init(fromURL:)`

Initialize the sequence with a MIDI file

``` swift
public convenience init(fromURL fileURL: URL) 
```

#### Parameters

  - fileURL: URL of MIDI File

### `init(fromData:)`

Initialize the sequence with a MIDI file data representation

``` swift
public convenience init(fromData data: Data) 
```

#### Parameters

  - fromData: Data representation of a MIDI file

## Properties

### `sequence`

Music sequence

``` swift
open var sequence: MusicSequence?
```

### `sequencePointer`

Pointer to Music Sequence

``` swift
open var sequencePointer: UnsafeMutablePointer<MusicSequence>?
```

### `tracks`

Array of AudioKit Music Tracks

``` swift
open var tracks 
```

### `loopEnabled`

Loop control

``` swift
open private(set) var loopEnabled: Bool = false
```

### `length`

Length of longest track in the sequence

``` swift
open var length: Duration 
```

### `rate`

Rate relative to the default tempo (BPM) of the track

``` swift
open var rate: Double 
```

### `tempo`

Tempo retrieved from the sequencer. Defaults to 120
NB:​ It looks at the currentPosition back in time for the last tempo event.
If the sequence is not started, it returns default 120
A sequence may contain several tempo events.

``` swift
open var tempo: Double 
```

### `allTempoEvents`

returns an array of (MusicTimeStamp, bpm) tuples
for all tempo events on the tempo track

``` swift
open var allTempoEvents: [(MusicTimeStamp, Double)] 
```

### `allTimeSignatureEvents`

Return and array of (MusicTimeStamp, TimeSignature) tuples

``` swift
open var allTimeSignatureEvents: [(MusicTimeStamp, TimeSignature)] 
```

### `isPlaying`

Whether or not the sequencer is currently playing

``` swift
open var isPlaying: Bool 
```

### `currentPosition`

Current Time

``` swift
open var currentPosition: Duration 
```

### `currentRelativePosition`

Current Time relative to sequencer length

``` swift
open var currentRelativePosition: Duration 
```

### `trackCount`

Track count

``` swift
open var trackCount: Int 
```

### `timeResolution`

Time Resolution, i.e., Pulses per quarter note

``` swift
open var timeResolution: UInt32 
```

## Methods

### `preroll()`

Preroll the music player. Call this function in advance of playback to reduce the sequencers
startup latency. If you call `play` without first calling this function, the sequencer will
call this function before beginning playback.

``` swift
public func preroll() 
```

### `toggleLoop()`

Set loop functionality of entire sequence

``` swift
public func toggleLoop() 
```

### `enableLooping()`

Enable looping for all tracks - loops entire sequence

``` swift
public func enableLooping() 
```

### `enableLooping(_:)`

Enable looping for all tracks with specified length

``` swift
public func enableLooping(_ loopLength: Duration) 
```

#### Parameters

  - loopLength: Loop length in beats

### `disableLooping()`

Disable looping for all tracks

``` swift
public func disableLooping() 
```

### `setLoopInfo(_:loopCount:)`

Set looping duration and count for all tracks

``` swift
public func setLoopInfo(_ duration: Duration, loopCount: Int) 
```

#### Parameters

  - duration: Duration of the loop in beats
  - loopCount: The number of time to repeat

### `setLength(_:)`

Set length of all tracks

``` swift
public func setLength(_ length: Duration) 
```

#### Parameters

  - length: Length of tracks in beats

### `setRate(_:)`

Set the rate of the sequencer

``` swift
public func setRate(_ rate: Double) 
```

#### Parameters

  - rate: Set the rate relative to the tempo of the track

### `setTempo(_:)`

Clears all existing tempo events and adds single tempo event at start
Will also adjust the tempo immediately if sequence is playing when called

``` swift
public func setTempo(_ bpm: Double) 
```

### `addTempoEventAt(tempo:position:)`

Add a  tempo change to the score

``` swift
public func addTempoEventAt(tempo bpm: Double, position: Duration) 
```

#### Parameters

  - bpm: Tempo in beats per minute
  - position: Point in time in beats

### `getTempo(at:)`

returns the tempo at a given position in beats

``` swift
public func getTempo(at position: MusicTimeStamp) -> Double 
```

if there is more than one event precisely at the requested position
it will return the most recently added
Will return default 120 if there is no tempo event at or before position

#### Parameters

  - at: Position at which the tempo is desired

### `getTimeSignature(at:)`

returns the time signature at a given position in beats

``` swift
public func getTimeSignature(at position: MusicTimeStamp) -> TimeSignature 
```

If there is more than one event precisely at the requested position
it will return the most recently added.
Will return 4/4 if there is no Time Signature event at or before position

#### Parameters

  - at: Position at which the time signature is desired

### `addTimeSignatureEvent(at:timeSignature:ticksPerMetronomeClick:thirtySecondNotesPerQuarter:clearExistingEvents:)`

Add a time signature event to start of tempo track
NB:​ will affect MIDI file layout but NOT sequencer playback

``` swift
public func addTimeSignatureEvent(at timeStamp: MusicTimeStamp = 0.0,
                                      timeSignature: TimeSignature,
                                      ticksPerMetronomeClick: MIDIByte = 24,
                                      thirtySecondNotesPerQuarter: MIDIByte = 8,
                                      clearExistingEvents: Bool = true) 
```

#### Parameters

  - at: MusicTimeStamp where time signature event will be placed
  - timeSignature: Time signature for added event
  - ticksPerMetronomeClick: MIDI clocks between metronome clicks (not PPQN), typically 24
  - thirtySecondNotesPerQuarter: Number of 32nd notes making a quarter, typically 8
  - clearExistingEvents: Flag that will clear other Time Signature Events from tempo track

### `duration(seconds:)`

Convert seconds into Duration

``` swift
public func duration(seconds: Double) -> Duration 
```

#### Parameters

  - seconds: time in seconds

### `seconds(duration:)`

Convert beats into seconds

``` swift
public func seconds(duration: Duration) -> Double 
```

#### Parameters

  - duration: Duration

### `play()`

Play the sequence

``` swift
public func play() 
```

### `stop()`

Stop the sequence

``` swift
public func stop() 
```

### `rewind()`

Rewind the sequence

``` swift
public func rewind() 
```

### `loadMIDIFile(_:)`

Load a MIDI file from the bundle (removes old tracks, if present)

``` swift
public func loadMIDIFile(_ filename: String) 
```

### `loadMIDIFile(fromURL:)`

Load a MIDI file given a URL (removes old tracks, if present)

``` swift
public func loadMIDIFile(fromURL fileURL: URL) 
```

### `loadMIDIFile(fromData:)`

Load a MIDI file given its data representation (removes old tracks, if present)

``` swift
public func loadMIDIFile(fromData data: Data) 
```

### `addMIDIFileTracks(_:useExistingSequencerLength:)`

Add tracks from MIDI file to existing sequencer

``` swift
public func addMIDIFileTracks(_ filename: String, useExistingSequencerLength: Bool = true) 
```

Will copy only MIDINoteMessage events

#### Parameters

  - filename: Location of the MIDI File
  - useExistingSequencerLength: flag for automatically setting length of new track to current sequence length

### `addMIDIFileTracks(_:useExistingSequencerLength:)`

Add tracks from MIDI file to existing sequencer

``` swift
public func addMIDIFileTracks(_ url: URL, useExistingSequencerLength: Bool = true) 
```

Will copy only MIDINoteMessage events

#### Parameters

  - filename: fromURL: URL of MIDI File
  - useExistingSequencerLength: flag for automatically setting length of new track to current sequence length

### `newTrack(_:)`

Get a new track

``` swift
public func newTrack(_ name: String = "Unnamed") -> MusicTrackManager? 
```

### `deleteTrack(trackIndex:)`

Delete track and remove it from the sequence
Not to be used during playback

``` swift
public func deleteTrack(trackIndex: Int) 
```

### `clearRange(start:duration:)`

Clear all non-tempo events from all tracks within the specified range

``` swift
public func clearRange(start: Duration, duration: Duration) 
```

#### Parameters

  - start: Start of the range to clear, in beats (inclusive)
  - duration: Length of time after the start position to clear, in beats (exclusive)

### `setTime(_:)`

Set the music player time directly

``` swift
public func setTime(_ time: MusicTimeStamp) 
```

#### Parameters

  - time: Music time stamp to set

### `genData()`

Generate NSData from the sequence

``` swift
public func genData() -> Data? 
```

### `debug()`

Print sequence to console

``` swift
public func debug() 
```

### `setGlobalMIDIOutput(_:)`

Set the midi output for all tracks

``` swift
@available(tvOS 12.0, *)
    public func setGlobalMIDIOutput(_ midiEndpoint: MIDIEndpointRef) 
```

### `nearestQuantizedPosition(quantizationInBeats:)`

Nearest time of quantized beat

``` swift
public func nearestQuantizedPosition(quantizationInBeats: Double) -> Duration 
```

### `previousQuantizedPosition(quantizationInBeats:)`

The last quantized beat

``` swift
public func previousQuantizedPosition(quantizationInBeats: Double) -> Duration 
```

### `nextQuantizedPosition(quantizationInBeats:)`

Next quantized beat

``` swift
public func nextQuantizedPosition(quantizationInBeats: Double) -> Duration 
```

### `hostTime(forBeats:)`

Returns the host time that will be (or was) played at the specified beat.
This function is valid only if the music player is playing.

``` swift
public func hostTime(forBeats inBeats: AVMusicTimeStamp) throws -> UInt64 
```

### `beats(forHostTime:)`

Returns the beat that will be (or was) played at the specified host time.
This function is valid only if the music player is playing.

``` swift
public func beats(forHostTime inHostTime: UInt64) throws -> AVMusicTimeStamp 
```
