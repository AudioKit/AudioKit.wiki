### AudioKit Version 5.2.3 (Stable Version)

<a href="https://linkify.me/az16KpX"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/winlogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://linkify.me/az16KpX">AudioKit for Windows</a>

<a href="https://github.com/AudioKit/AudioKit/releases"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/maclogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/AudioKit/AudioKit/releases">AudioKit for Mac</a>

<a href="https://github.com/AudioKit/AudioKit/releases"><img src="https://www.rvmis.com/vendor/Tux.svg.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/AudioKit/AudioKit/releases">AudioKit for Linux</a>






  - [FormatConverter](./FormatConverter):
    FormatConverter wraps the more complex AVFoundation and CoreAudio audio conversions in an easy to use format.
  - [WaveformDataRequest](./WaveformDataRequest):
    Request to get data out of an audio file
  - [AudioEngine](./AudioEngine):
    AudioKit's wrapper for AVAudioEngine
  - [AudioEngine.InputNode](./AudioEngine_InputNode):
    Input node mixer
  - [Settings](./Settings):
    Global settings for AudioKit
  - [Table](./Table):
    A table of values accessible as a waveform or lookup mechanism
  - [ThreadLockedAccessor](./ThreadLockedAccessor):
    A property wrapper that ensures atomic access to a value, meaning thread-safe with implicit serial read/write access.
  - [BluetoothMIDIButton](./BluetoothMIDIButton):
    A button that will pull up a Bluetooth MIDI menu
  - [MIDIClockListener](./MIDIClockListener):
    This class is used to count midi clock events and inform observers
    every 24 pulses (1 quarter note)
  - [MIDIMonoPolyListener](./MIDIMonoPolyListener):
    This class probably needs to support observers as well
    so that a client may be able to be notified of state changes
  - [MIDIOMNIListener](./MIDIOMNIListener):
    This class probably needs to support observers as well
    so that a client may be able to be notified of state changes
  - [MIDISystemRealTimeListener](./MIDISystemRealTimeListener):
    This MIDIListener looks for midi system real time (SRT)
    midi system messages.
  - [MIDITempoListener](./MIDITempoListener):
    A AudioKit midi listener that looks at midi clock messages and calculates a BPM
  - [MIDI](./MIDI):
    MIDI input and output handler
  - [MIDICallbackInstrument](./MIDICallbackInstrument):
    MIDI Instrument that triggers functions on MIDI note on/off commands
    This is used mostly with the AppleSequencer sending to a MIDIEndpointRef
    Another callback instrument, CallbackInstrument
    You will need to enable "Background Modes - Audio" in your project for this to work.
  - [MIDINoteDuration](./MIDINoteDuration):
    MIDI Note Duration
  - [MIDIFileTrackNoteMap](./MIDIFileTrackNoteMap):
    Get the MIDI events which occur inside a MIDI track in a MIDI file
  - [MIDIInstrument](./MIDIInstrument):
    A version of Instrument specifically targeted to instruments that
    should be triggerable via MIDI or sequenced with the sequencer.
  - [MIDIPlayer](./MIDIPlayer):
    Simple MIDI Player based on Apple's AVAudioSequencer which has limited capabilities
  - [MIDISampler](./MIDISampler):
    MIDI receiving Sampler
  - [MIDIHelper](./MIDIHelper):
    Helper functions for MIDI
  - [MIDITimeout](./MIDITimeout):
    A class that performs an action block, then starts a timer that
    catches timeout conditions where a response is not received.
    Since the external caller is responsible for what constitues succes,
    they are expected to call succeed() which will prevent timeout from
    happening.
  - [Delay](./Delay):
    AudioKit version of Apple's Delay Audio Unit
  - [Decimator](./Decimator):
    AudioKit version of Apple's Decimator Audio Unit
  - [Distortion](./Distortion):
    AudioKit version of Apple's Distortion Audio Unit
  - [RingModulator](./RingModulator):
    AudioKit version of Apple's RingModulator Audio Unit
  - [Compressor](./Compressor):
    AudioKit version of Apple's Compressor Audio Unit
  - [DynamicsProcessor](./DynamicsProcessor):
    AudioKit version of Apple's DynamicsProcessor Audio Unit
  - [Expander](./Expander):
    AudioKit version of Apple's Expander Audio Unit
  - [PeakLimiter](./PeakLimiter):
    AudioKit version of Apple's PeakLimiter Audio Unit
  - [BandPassFilter](./BandPassFilter):
    AudioKit version of Apple's BandPassFilter Audio Unit
  - [HighPassFilter](./HighPassFilter):
    AudioKit version of Apple's HighPassFilter Audio Unit
  - [HighShelfFilter](./HighShelfFilter):
    AudioKit version of Apple's HighShelfFilter Audio Unit
  - [LowPassFilter](./LowPassFilter):
    AudioKit version of Apple's LowPassFilter Audio Unit
  - [LowShelfFilter](./LowShelfFilter):
    AudioKit version of Apple's LowShelfFilter Audio Unit
  - [ParametricEQ](./ParametricEQ):
    AudioKit version of Apple's ParametricEQ Audio Unit
  - [Reverb](./Reverb):
    AudioKit version of Apple's Reverb Audio Unit
  - [PlaygroundNoiseGenerator](./PlaygroundNoiseGenerator):
    Pure Swift Noise Generator
  - [PlaygroundOscillator](./PlaygroundOscillator):
    Pure Swift oscillator
  - [Mixer](./Mixer):
    AudioKit version of Apple's Mixer Node. Mixes a variadic list of Nodes.
  - [NodeParameter](./NodeParameter):
    NodeParameter wraps AUParameter in a user-friendly interface and adds some AudioKit-specific functionality.
    New version for use with Parameter property wrapper.
  - [AppleSampler](./AppleSampler):
    Sampler audio generation.
  - [PresetBuilder](./PresetBuilder):
    Builds presets for Apple sampler to read from
  - [AudioPlayer](./AudioPlayer):
    Wrapper for AVAudioPlayerNode with a simplified API. The player exists in two interchangeable modes
    either playing from memory (isBuffered) or streamed from disk. Longer files are recommended to be
    played from disk. If you want seamless looping then buffer it. You can still loop from disk, but the
    loop will not be totally seamless.
  - [MultiSegmentAudioPlayer](./MultiSegmentAudioPlayer):
    audio player that can schedule many file segments
  - [TimePitch](./TimePitch):
    AudioKit version of Apple's TimePitch Audio Unit
  - [VariSpeed](./VariSpeed):
    AudioKit version of Apple's VariSpeed Audio Unit
  - [AppleSequencer](./AppleSequencer):
    Sequencer based on tried-and-true CoreAudio/MIDI Sequencing
  - [MusicTrackManager](./MusicTrackManager):
    Wrapper for internal Apple MusicTrack
  - [AmplitudeTap](./AmplitudeTap):
    Tap to do amplitude analysis on any node.
    start() will add the tap, and stop() will remove it.
  - [BaseTap](./BaseTap):
    Base class for AudioKit taps using AVAudioEngine installTap
  - [FFTTap](./FFTTap):
    FFT Calculation for any node
  - [MultiChannelInputNodeTap.WriteableFile](./MultiChannelInputNodeTap_WriteableFile):
    An inner class to represent one channel of data to record to file
  - [MultiChannelInputNodeTap](./MultiChannelInputNodeTap):
    MultiChannelInputNodeTap is a tap intended to process multiple channels of audio
    from AVAudioInputNode, or the AVAudioEngine's inputNode. In the case of the engine
    the input node will have a set of channels that correspond to the hardware being
    used. This class will read from those channels and write discrete mono files for
    each similar to how common DAWs record multiple channels from multiple inputs.
  - [NodeRecorder](./NodeRecorder):
    Simple audio recorder class, requires a minimum buffer length of 128 samples (.short)
  - [RawDataTap](./RawDataTap):
    Get the raw data for any node
  - [AudioKitAU](./AudioKitAU):
    AudioUnit which instantiates a DSP kernel based on the componentSubType.
  - [CallbackInstrument](./CallbackInstrument):
    New sample-accurate version of CallbackInstrument
    Old CallbackInstrument renamed to MIDICallbackInstrument
    If you have used this before, you should be able to simply switch to MIDICallbackInstrument
  - [Fader](./Fader):
    Stereo Fader.
  - [StereoFieldLimiter](./StereoFieldLimiter):
    Stereo StereoFieldLimiter
  - [Sequencer](./Sequencer):
    Open-source AudioKit Sequencer
  - [SequencerTrack](./SequencerTrack):
    Audio player that loads a sample into memory
  - [FormatConverter.BitDepthRule](./FormatConverter_BitDepthRule):
    An option to block upsampling to a higher bit depth than the source.
    For example, converting to 24bit from 16 doesn't have much benefit
  - [Settings.SessionCategory](./Settings_SessionCategory):
    Enum of available AVAudioSession Categories
  - [Settings.BufferLength](./Settings_BufferLength):
    Enum of available buffer lengths
    from Shortest: 2 power 5 samples (32 samples = 0.7 ms @ 44100 kz)
    to Longest: 2 power 12 samples (4096 samples = 92.9 ms @ 44100 Hz)
  - [TableType](./TableType):
    Supported default table types
  - [MIDIControl](./MIDIControl):
    Common name of MIDI Control number from MIDIByte
  - [MIDICustomMetaEventType](./MIDICustomMetaEventType):
    MIDI Custom Meta Event Type
  - [MIDIStatusType](./MIDIStatusType):
    Potential MIDI Status messages
  - [MIDISystemCommand](./MIDISystemCommand):
    MIDI System Command
  - [MIDISystemCommandType](./MIDISystemCommandType):
    MIDI System Command Type
  - [MIDISystemRealTimeListener.SRTState](./MIDISystemRealTimeListener_SRTState):
    System real-tiem state
  - [MIDITimeFormat](./MIDITimeFormat):
    MIDI Time Format
  - [MIDIFileChunkType](./MIDIFileChunkType):
    MIDI FIle Chunk type
  - [SampleTriggerMode](./SampleTriggerMode):
    Type of triggering to use
  - [AppleSequencer.MusicPlayerTimeConversionError](./AppleSequencer_MusicPlayerTimeConversionError)
  - [TimeSignature.TimeSignatureBottomValue](./TimeSignature_TimeSignatureBottomValue):
    Denominator of the time signature
  - [AnalysisMode](./AnalysisMode):
    Tyep of analysis
  - [StereoMode](./StereoMode):
    How to deal with stereo signals
  - [FFTValidBinCount](./FFTValidBinCount):
    Valid results of 2^n where n is an integer
  - [AVAudioPCMBuffer.Peak](./AVAudioPCMBuffer_Peak):
    Local maximum containing the time, frame position and  amplitude
  - [FormatConverter.Options](./FormatConverter_Options):
    The conversion options, leave any property nil to adopt the value of the input file
    bitRate assumes a stereo bit rate and the converter will half it for mono
  - [AudioUnitPropertyListener](./AudioUnitPropertyListener):
    Listener to properties in an audio unit
  - [Device](./Device):
    Wrapper for audio device selection
  - [MIDICustomMetaEvent](./MIDICustomMetaEvent):
    MIDI Custom Meta Event
  - [MIDIStatus](./MIDIStatus):
    MIDI Status Message
  - [EndpointInfo](./EndpointInfo):
    Information about a MIDI Endpoint
  - [MIDIEvent](./MIDIEvent):
    A container for the values that define a MIDI event
  - [MIDIFile](./MIDIFile):
    MIDI File
  - [MIDIFileChunkEvent](./MIDIFileChunkEvent):
    MIDI File Chunk Event
  - [MIDIFileTempoTrack](./MIDIFileTempoTrack):
    MIDI File Tempo Track
  - [MIDIFileTrack](./MIDIFileTrack):
    MIDI File Track
  - [MIDIFileTrackChunk](./MIDIFileTrackChunk):
    MIDI File Track Chunk
  - [MIDINoteData](./MIDINoteData):
    Struct holding revelant data for MusicTrackManager note events
  - [MIDISysExMessage](./MIDISysExMessage):
    MIDI System Exclusive Message
  - [MIDIVariableLengthQuantity](./MIDIVariableLengthQuantity):
    MIDI Varialbe Length Quantity
  - [NodeParameterDef](./NodeParameterDef):
    Definition or specification of a node parameter
  - [Parameter](./Parameter):
    Wraps NodeParameter so we can easily assign values to it.
  - [AppleMIDIEvent](./AppleMIDIEvent):
    Apple MIDI Event
  - [MIDIProgramChangeEvent](./MIDIProgramChangeEvent):
    MIDI Program Change Event
  - [TimeSignature](./TimeSignature):
    Time Signature
  - [Duration](./Duration):
    Container for the notion of time in sequencing
  - [MultiChannelInputNodeTap.FileChannel](./MultiChannelInputNodeTap_FileChannel):
    a file name and its associated input channel
  - [AutomationCurve](./AutomationCurve):
    An automation curve (with curved segments) suitable for any time varying parameter.
    Includes functions for manipulating automation curves and conversion to linear automation ramps
    used by DSP code.
  - [NoteEventSequence](./NoteEventSequence):
    A value type for sequences.

# Protocols

  - [Occupiable](./Occupiable):
    Anything that can hold a value (strings, arrays, etc)
  - [MIDIMessage](./MIDIMessage):
    MIDI Message Protocol
  - [MIDIBeatObserver](./MIDIBeatObserver):
    Protocol so that clients may observe beat events
  - [ObserverProtocol](./ObserverProtocol):
    Observer protocol
  - [MIDISystemRealTimeObserver](./MIDISystemRealTimeObserver):
    MIDI System Real Time Observer
  - [MIDITempoObserver](./MIDITempoObserver):
    MIDI Tempo Observer
  - [MIDIFileChunk](./MIDIFileChunk):
    MIDI File Chunk Protocol
  - [MIDIListener](./MIDIListener):
    MIDI Listener protocol
  - [MIDITransformer](./MIDITransformer):
    MIDI Transformer converting an array of MIDI events into another array
  - [NamedNode](./NamedNode):
    Protocol to allow nice printouts for debugging connections
  - [Node](./Node):
    Node in an audio graph.
  - [HasInternalConnections](./HasInternalConnections)
  - [DynamicWaveformNode](./DynamicWaveformNode):
    Protocol mostly to support DynamicOscillator in SoundpipeAudioKit, but could be used elsewhere
  - [NodeParameterType](./NodeParameterType):
    Base protocol for any type supported by @Parameter
  - [StreamableAudioSegment](./StreamableAudioSegment)
  - [MultiChannelInputNodeTapDelegate](./MultiChannelInputNodeTapDelegate):
    Delegate for the Mutli-Channel Input Node Tap
  - [Triggerable](./Triggerable):
    To allow nodes to be triggered
  - [Gated](./Gated):
    To allow nodes to be gated
  - [MIDITriggerable](./MIDITriggerable):
    To allow nodes to be triggered via MIDI info

# Global Typealiases

  - [DeviceID](./DeviceID):
    DeviceID isan AudioDeviceID on macOS
  - [DeviceID](./DeviceID):
    DeviceID is a string on iOS
  - [AUValue](./AUValue):
    Normally set in AVFoundation or AudioToolbox,
    we create it here so users don't have to import those frameworks
  - [MIDIByte](./MIDIByte):
    MIDI Type Alias making it clear that you're working with MIDI
  - [MIDIWord](./MIDIWord):
    MIDI Type Alias making it clear that you're working with MIDI
  - [MIDINoteNumber](./MIDINoteNumber):
    MIDI Type Alias making it clear that you're working with MIDI
  - [MIDIVelocity](./MIDIVelocity):
    MIDI Type Alias making it clear that you're working with MIDI
  - [MIDIChannel](./MIDIChannel):
    MIDI Type Alias making it clear that you're working with MIDI
  - [SampleIndex](./SampleIndex):
    Sample type alias making it clear when you're workin with samples
  - [FloatChannelData](./FloatChannelData):
    2D array of stereo audio data
  - [CVoidCallback](./CVoidCallback):
    Callback function that can be called from C
  - [CMIDICallback](./CMIDICallback):
    Callback function that can be called from C
  - [BPMType](./BPMType):
    Type to store tempo in BeatsPerMinute
  - [MIDICallback](./MIDICallback):
    Function type for MIDI callbacks
  - [BPM](./BPM):
    Type alias for Tempo to make it clear when we're working with tempo in beats per minute

# Global Functions

  - [CheckError(\_:​)](./CheckError\(__\))
  - [fourCC(\_:​)](./fourCC\(__\)):
    Helper function to convert codes for Audio Units
  - [loadAudioSignal(audioURL:​)](./loadAudioSignal\(audioURL_\)):
    Load the audio information from a url to an audio file
    Returns the floating point array of values, sample rate, and frame count
  - [Log(\_:​log:​type:​file:​function:​line:​)](./Log\(__log_type_file_function_line_\)):
    Wrapper for  os\_log logging system. It currently shows filename,  function, and line number,
    but that might be removed if it shows any negative performance impact (Apple recommends against it).
  - [ceil(\_:​)](./ceil\(__\)):
    Upper bound of a duration, in beats
  - [instantiate(generator:​)](./instantiate\(generator_\)):
    Create a generator for the given unique identifier
  - [instantiate(instrument:​)](./instantiate\(instrument_\)):
    Create an instrument for the given unique identifier
  - [instantiate(effect:​)](./instantiate\(effect_\)):
    Create an effect for the given unique identifier
  - [instantiate(mixer:​)](./instantiate\(mixer_\)):
    Create a mixer for the given unique identifier

# Global Variables

  - [noteOnByte](./noteOnByte):
    Note on shortcut
  - [noteOffByte](./noteOffByte):
    Note off shortcut

# Extensions

  - [AUParameterTree](./AUParameterTree)
  - [AUValue](./AUValue)
  - [AVAudioEngine](./AVAudioEngine)
  - [AVAudioFile](./AVAudioFile)
  - [AVAudioMixerNode](./AVAudioMixerNode)
  - [AVAudioPCMBuffer](./AVAudioPCMBuffer)
  - [AVAudioTime](./AVAudioTime)
  - [AVURLAsset](./AVURLAsset)
  - [Array](./Array)
  - [AudioComponentDescription](./AudioComponentDescription)
  - [AudioUnitParameterOptions](./AudioUnitParameterOptions)
  - [Bool](./Bool)
  - [CGFloat](./CGFloat)
  - [DSPSplitComplex](./DSPSplitComplex)
  - [Double](./Double)
  - [Int](./Int)
  - [MIDIByte](./MIDIByte)
  - [OSLog](./OSLog)
  - [ParameterAutomationPoint](./ParameterAutomationPoint)
  - [RangeReplaceableCollection](./RangeReplaceableCollection)
  - [Sequence](./Sequence)
  - [String](./String)
