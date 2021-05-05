# MusicTrackManager

Wrapper for internal Apple MusicTrack

``` swift
open class MusicTrackManager 
```

## Initializers

### `init(name:)`

Initialize with a name

``` swift
public init(name: String = "Unnamed") 
```

#### Parameters

  - name: Name of the track

### `init(musicTrack:name:)`

Initialize with a music track

``` swift
public init(musicTrack: MusicTrack, name: String = "Unnamed") 
```

#### Parameters

  - musicTrack: An Apple Music Track
  - name: Name for the track

### `init(musicTrack:sequencer:)`

Initialize with a music track and the NoteEventSequence

``` swift
public init(musicTrack: MusicTrack, sequencer: AppleSequencer) 
```

#### Parameters

  - musicTrack: An Apple Music Track

## Properties

### `eventData`

Array of Apple MIDI Events

``` swift
open var eventData: [AppleMIDIEvent]? 
```

### `noteData`

Array of Apple MIDI Events

``` swift
open var noteData: [AppleMIDIEvent]? 
```

### `programChangeEvents`

Array of MIDI Program Change Events

``` swift
open var programChangeEvents: [MIDIProgramChangeEvent] 
```

### `internalMusicTrack`

The representation of Apple's underlying music track

``` swift
open var internalMusicTrack: MusicTrack?
```

### `initMusicTrack`

A copy of the original track at init

``` swift
open var initMusicTrack: MusicTrack?
```

### `sequencer`

Sequencer this music track is part of

``` swift
open var sequencer 
```

### `trackPointer`

Pointer to the Music Track

``` swift
open var trackPointer: UnsafeMutablePointer<MusicTrack>?
```

### `initTrackPointer`

Pointer to the initial music track

``` swift
open var initTrackPointer: UnsafeMutablePointer<MusicTrack>?
```

### `isNotEmpty`

Nicer function for not empty

``` swift
open var isNotEmpty: Bool 
```

### `length`

Total duration of the music track

``` swift
open var length: MusicTimeStamp 
```

### `initLength`

Total duration of the music track

``` swift
open var initLength: MusicTimeStamp 
```

### `isEmpty`

Determine if the sequence is empty

``` swift
open var isEmpty: Bool 
```

## Methods

### `debug()`

Get debug information

``` swift
public func debug() 
```

### `setNodeOutput(_:)`

Set the Node Output

``` swift
public func setNodeOutput(_ node: AUNode) 
```

#### Parameters

  - node: Apple AUNode for output

### `setLoopInfo(_:numberOfLoops:)`

Set loop info

``` swift
public func setLoopInfo(_ duration: Duration, numberOfLoops: Int) 
```

#### Parameters

  - duration: How long the loop will last, from the end of the track backwards
  - numberOfLoops: how many times to loop. 0 is infinte

### `setLength(_:)`

Set length
If any of your notes are longer than the new length, this will truncate those notes
This will truncate your sequence if you shorten it - so make a copy if you plan on doing that.

``` swift
public func setLength(_ duration: Duration) 
```

#### Parameters

  - duration: How long the loop will last, from the end of the track backwards

### `setLengthSoft(_:)`

A less destructive and simpler way to set the length

``` swift
public func setLengthSoft(_ duration: Duration) 
```

#### Parameters

  - duration:

### `clear()`

Clear all events from the track

``` swift
public func clear() 
```

### `clearMetaEvents()`

Clear meta events from the track

``` swift
public func clearMetaEvents() 
```

### `clearSysExEvents()`

Clear SysEx events from the track

``` swift
public func clearSysExEvents() 
```

### `clearNote(_:)`

Clear a specific note

``` swift
public func clearNote(_ note: MIDINoteNumber) 
```

### `clearRange(start:duration:)`

Clear all events from this track within the specified range

``` swift
public func clearRange(start: Duration, duration: Duration) 
```

#### Parameters

  - start: Start of the range to clear, in beats (inclusive)
  - duration: Length of time after the start position to clear, in beats (exclusive)

### `add(noteNumber:velocity:position:duration:channel:)`

Add Note to sequence

``` swift
public func add(noteNumber: MIDINoteNumber,
                    velocity: MIDIVelocity,
                    position: Duration,
                    duration: Duration,
                    channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: The MIDI note number to insert
  - velocity: The velocity to insert note at
  - position: Where in the sequence to start the note (expressed in beats)
  - duration: How long to hold the note (would be better if they let us just use noteOffs...oh well)
  - channel: MIDI channel for this note

### `add(midiNoteData:)`

Add Note to sequence with MIDINoteData

``` swift
public func add(midiNoteData: MIDINoteData) 
```

#### Parameters

  - midiNoteData: MIDINoteData containing relevant note details

### `replaceMIDINoteData(with:)`

Erases current note events and recreates track from note data in MIDINoteData array
Order of structs in array is irrelevant

``` swift
public func replaceMIDINoteData(with trackMIDINoteData: [MIDINoteData]) 
```

#### Parameters

  - midiNoteData: MIDINoteData array containing relevant note details

### `addController(_:value:position:channel:)`

Add Controller change to sequence

``` swift
public func addController(_ controller: MIDIByte,
                              value: MIDIByte,
                              position: Duration,
                              channel: MIDIChannel = 0) 
```

#### Parameters

  - controller: The MIDI controller to insert
  - value: The velocity to insert note at
  - position: Where in the sequence to start the note (expressed in beats)
  - channel: MIDI channel for this note

### `addAftertouch(_:pressure:position:channel:)`

Add polyphonic key pressure (a.k.a aftertouch)

``` swift
public func addAftertouch(_ noteNumber: MIDINoteNumber,
                              pressure: MIDIByte,
                              position: Duration, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: Note to apply the pressure to
  - pressure: Amount of pressure
  - position: Where in the sequence to start the note (expressed in beats)
  - channel: MIDI channel for this event

### `addChannelAftertouch(pressure:position:channel:)`

Add channel pressure (a.k.a. global aftertouch)

``` swift
public func addChannelAftertouch(pressure: MIDIByte,
                                     position: Duration,
                                     channel: MIDIChannel = 0) 
```

#### Parameters

  - pressure: Amount of pressure
  - position: Where in the sequence to start the note (expressed in beats)
  - channel: MIDI channel for this event

### `addSysEx(_:position:)`

Add SysEx message to sequence

``` swift
public func addSysEx(_ data: [MIDIByte], position: Duration) 
```

#### Parameters

  - data: The MIDI data byte array - standard SysEx start and end messages are added automatically
  - position: Where in the sequence to start the note (expressed in beats)

### `addPitchBend(_:position:channel:)`

Add Pitch Bend change to sequence

``` swift
public func addPitchBend(_ value: Int = 8_192,
                             position: Duration,
                             channel: MIDIChannel = 0) 
```

  - 8192 is no pitch bend.

#### Parameters

  - value: The value of pitchbend. The valid range of values is 0 to 16383 (128 ^ 2 values).
  - position: Where in the sequence to insert pitchbend info (expressed in beats)
  - channel: MIDI channel to insert pitch bend on

### `resetPitchBend(position:channel:)`

Add Pitch Bend reset to sequence

``` swift
public func resetPitchBend(position: Duration, channel: MIDIChannel = 0) 
```

#### Parameters

  - position: Where in the sequence to insert pitchbend info (expressed in beats)
  - channel: MIDI channel to insert pitch bend reset on

### `getMIDINoteData()`

Get an array of all the MIDI Note data in the internalMusicTrack
Modifying this array alone will not change the internalMusicTrack

``` swift
public func getMIDINoteData() -> [MIDINoteData] 
```

NB: The data is generated sequentially, but maintaining the order in not important

### `copyAndMergeTo(musicTrack:)`

Copy this track to another track

``` swift
public func copyAndMergeTo(musicTrack: MusicTrackManager) 
```

#### Parameters

  - musicTrack: Destination track to copy this track to

### `copyOf()`

Copy this track to another track

``` swift
public func copyOf() -> MusicTrackManager? 
```

  - returns a copy of this track that can be edited independently

### `resetToInit()`

Reset to initial values

``` swift
public func resetToInit() 
```

### `setMIDIOutput(_:)`

Set the MIDI Ouput

``` swift
@available(tvOS 12.0, *)
    public func setMIDIOutput(_ endpoint: MIDIEndpointRef) 
```

#### Parameters

  - endpoint: MIDI Endpoint Port
