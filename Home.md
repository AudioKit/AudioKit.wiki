# Types

  - [FormatConverter](./FormatConverter):
    FormatConverter wraps the more complex AVFoundation and CoreAudio audio conversions in an easy to use format.
  - [WaveformDataRequest](./WaveformDataRequest):
    Request to get data out of an audio file
  - [AudioKitAU](./AudioKitAU):
    AudioUnit which instantiates a DSP kernel based on the componentSubType.
  - [AudioEngine](./AudioEngine):
    AudioKit's wrapper for AVAudioEngine
  - [AudioEngine.InputNode](./AudioEngine_InputNode):
    Input node mixer
  - [TuningTableETNN](./TuningTableETNN):
    helper object to simulate a Swift tuple for ObjC interoperability
  - [TuningTableDelta12ET](./TuningTableDelta12ET):
    helper object to simulate a Swift tuple for ObjC interoperability
  - [TuningTable](./TuningTable):
    TuningTable provides high-level methods to create musically useful tuning tables
  - [TuningTableBase](./TuningTableBase):
    TuningTableBase provides low-level methods for creating
    arbitrary mappings of midi note numbers to musical frequencies
    The default behavior is "12-tone equal temperament" so
    we can integrate in non-microtonal settings with backwards compatibility
  - [Settings](./Settings):
    Global settings for AudioKit
  - [Table](./Table):
    A table of values accessible as a waveform or lookup mechanism
  - [CallbackLoop](./CallbackLoop):
    Class to handle updating via CADisplayLink
  - [ThreadLockedAccessor](./ThreadLockedAccessor):
    A property wrapper that ensures atomic access to a value, meaning thread-safe with implicit serial read/write access.
    Multiple read accesses can potentially read at the same time, just not during a write.
    By using `pthread` to do the locking, this safer then using a `DispatchQueue/barrier` as there isn't a chance of priority inversion.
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
  - [CallbackInstrument](./CallbackInstrument):
    New sample-accurate version of CallbackInstrument
    Old CallbackInstrument renamed to MIDICallbackInstrument
    If you have used this before, you should be able to simply switch to MIDICallbackInstrument
  - [Delay](./Delay):
    AudioKit version of Apple's Delay Audio Unit
  - [StereoDelay](./StereoDelay):
    Stereo delay-line with stereo (linked dual mono) and ping-pong modes
    TODO: This node needs tests
  - [VariableDelay](./VariableDelay):
    A delay line with cubic interpolation.
  - [BitCrusher](./BitCrusher):
    This will digitally degrade a signal.
  - [Clipper](./Clipper):
    Clips a signal to a predefined limit, in a "soft" manner, using one of three methods.
  - [Decimator](./Decimator):
    AudioKit version of Apple's Decimator Audio Unit
  - [DiodeClipper](./DiodeClipper):
    Clips a signal to a predefined limit, in a "soft" manner, using one of three
    methods.
  - [Distortion](./Distortion):
    AudioKit version of Apple's Distortion Audio Unit
  - [RingModulator](./RingModulator):
    AudioKit version of Apple's RingModulator Audio Unit
  - [TanhDistortion](./TanhDistortion):
    Distortion using a modified hyperbolic tangent function.
  - [Compressor](./Compressor):
    AudioKit version of Apple's Compressor Audio Unit
  - [DynamicRangeCompressor](./DynamicRangeCompressor):
    Dynamic range compressor from Faust
  - [DynamicsProcessor](./DynamicsProcessor):
    AudioKit version of Apple's DynamicsProcessor Audio Unit
  - [Expander](./Expander):
    AudioKit version of Apple's Expander Audio Unit
  - [PeakLimiter](./PeakLimiter):
    AudioKit version of Apple's PeakLimiter Audio Unit
  - [TransientShaper](./TransientShaper):
    Transient shaper
  - [AmplitudeEnvelope](./AmplitudeEnvelope):
    Triggerable classic ADSR envelope
  - [Tremolo](./Tremolo):
    Table-lookup tremolo with linear interpolation
  - [BandPassButterworthFilter](./BandPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [BandPassFilter](./BandPassFilter):
    AudioKit version of Apple's BandPassFilter Audio Unit
  - [BandRejectButterworthFilter](./BandRejectButterworthFilter):
    These filters are Butterworth second-order IIR filters.
    They offer an almost flat passband and very good precision and stopband attenuation.
  - [DCBlock](./DCBlock):
    Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])  
    Based on work by Perry Cook.
  - [EqualizerFilter](./EqualizerFilter):
    A 2nd order tunable equalization filter that provides a
    peak/notch filter for building parametric/graphic equalizers.
    With gain above 1, there will be a peak at the center frequency
    with a width dependent on bandwidth. If gain is less than 1, a notch is
    formed around the center frequency.
  - [FormantFilter](./FormantFilter):
    When fed with a pulse train, it will generate a series of overlapping grains.
    Overlapping will occur when 1/freq \< dec, but there is no upper limit on the number of overlaps.
  - [HighPassButterworthFilter](./HighPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [HighPassFilter](./HighPassFilter):
    AudioKit version of Apple's HighPassFilter Audio Unit
  - [HighShelfFilter](./HighShelfFilter):
    AudioKit version of Apple's HighShelfFilter Audio Unit
  - [HighShelfParametricEqualizerFilter](./HighShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [KorgLowPassFilter](./KorgLowPassFilter):
    Analogue model of the Korg 35 Lowpass Filter
  - [LowPassButterworthFilter](./LowPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [LowPassFilter](./LowPassFilter):
    AudioKit version of Apple's LowPassFilter Audio Unit
  - [LowShelfFilter](./LowShelfFilter):
    AudioKit version of Apple's LowShelfFilter Audio Unit
  - [LowShelfParametricEqualizerFilter](./LowShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [ModalResonanceFilter](./ModalResonanceFilter):
    A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
    using  passing an impulse through a combination of modal filters.
  - [MoogLadder](./MoogLadder):
    Moog Ladder is an new digital implementation of the Moog ladder filter
    based on the work of Antti Huovilainen, described in the paper
    "Non-Linear Digital Implementation of the Moog Ladder Filter" (Proceedings of DaFX04, Univ of Napoli).
    This implementation is probably a more accurate digital representation of the original analogue filter.
  - [ParametricEQ](./ParametricEQ):
    AudioKit version of Apple's ParametricEQ Audio Unit
  - [PeakingParametricEqualizerFilter](./PeakingParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [ResonantFilter](./ResonantFilter):
    The output for reson appears to be very hot, so take caution when using this module.
  - [RolandTB303Filter](./RolandTB303Filter):
    Emulation of the Roland TB-303 filter
  - [StringResonator](./StringResonator):
    AKStringResonator passes the input through a network composed of comb,
    low-pass and all-pass filters, similar to the one used in some versions of the
    Karplus-Strong algorithm, creating a string resonator effect. The fundamental frequency
    of the “string” is controlled by the fundamentalFrequency.  
    This operation can be used to simulate sympathetic resonances to an input signal.
  - [ThreePoleLowpassFilter](./ThreePoleLowpassFilter):
    3-pole (18 db/oct slope) Low-Pass filter with resonance and tanh distortion.
  - [ToneComplementFilter](./ToneComplementFilter):
    A complement to the AKLowPassFilter.
  - [ToneFilter](./ToneFilter):
    A first-order recursive low-pass filter with variable frequency response.
  - [AutoWah](./AutoWah):
    An automatic wah effect, ported from Guitarix via Faust.
  - [DynaRageCompressor](./DynaRageCompressor):
    DynaRage Tube Compressor | Based on DynaRage Tube Compressor RE for Reason
    by Devoloop Srls
  - [RhinoGuitarProcessor](./RhinoGuitarProcessor):
    Guitar head and cab simulator.
  - [Chorus](./Chorus):
    Shane's Chorus
  - [Flanger](./Flanger):
    Stereo Flanger
  - [Phaser](./Phaser):
    This is a stereo phaser, generated from Faust code taken from the Guitarix project.
  - [PitchShifter](./PitchShifter):
    Faust-based pitch shfiter
  - [ChowningReverb](./ChowningReverb):
    This is was built using the JC reverb implentation found in FAUST.
    According to the source code, the specifications for this implementation were
    found on an old SAIL DART backup tape.
  - [CombFilterReverb](./CombFilterReverb):
    This filter reiterates input with an echo density determined by loopDuration.
    The attenuation rate is independent and is determined by reverbDuration, the
    reverberation duration (defined as the time in seconds for a signal to decay to 1/1000,
    or 60dB down from its original amplitude). Output from a comb filter will appear
    only after loopDuration seconds.
  - [Convolution](./Convolution):
    This module will perform partitioned convolution on an input signal using an
    ftable as an impulse response.
    TOOD: This node needs to be tested
  - [CostelloReverb](./CostelloReverb):
    8 delay line stereo FDN reverb, with feedback matrix based upon physical
    modeling scattering junction of 8 lossless waveguides of equal characteristic impedance.
  - [FlatFrequencyResponseReverb](./FlatFrequencyResponseReverb):
    This filter reiterates the input with an echo density determined by loop time. The attenuation rate is
    independent and is determined by the reverberation time (defined as the time in seconds for a signal to
    decay to 1/1000, or 60dB down from its original amplitude).  Output will begin to appear immediately.
  - [Reverb](./Reverb):
    AudioKit version of Apple's Reverb Audio Unit
  - [ZitaReverb](./ZitaReverb):
    8 FDN stereo zitareverb algorithm, imported from Faust.
  - [BrownianNoise](./BrownianNoise):
    Brownian noise generator
  - [PinkNoise](./PinkNoise):
    Faust-based pink noise generator
  - [WhiteNoise](./WhiteNoise):
    White noise generator
  - [DynamicOscillator](./DynamicOscillator):
    Reads from the table sequentially and repeatedly at given frequency.
    Linear interpolation is applied for table look up from internal phase values.
  - [FMOscillator](./FMOscillator):
    Classic FM Synthesis audio generation.
  - [MorphingOscillator](./MorphingOscillator):
    This is an oscillator with linear interpolation that is capable of morphing
    between an arbitrary number of wavetables.
  - [Oscillator](./Oscillator):
    Reads from the table sequentially and repeatedly at given frequency.
    Linear interpolation is applied for table look up from internal phase values.
  - [PWMOscillator](./PWMOscillator):
    Casio-style phase distortion with "pivot point" on the X axis This module is
    designed to emulate the classic phase distortion synthesis technique. From
    the mid 90's. The technique reads the first and second halves of the ftbl at
    different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [PhaseDistortionOscillator](./PhaseDistortionOscillator):
    Casio-style phase distortion with "pivot point" on the X axis
    This module is designed to emulate the classic phase distortion synthesis technique.
    From the mid 90's. The technique reads the first and second halves of the ftbl
    at different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [Drip](./Drip):
    Physical model of the sound of dripping water.
    When triggered, it will produce a droplet of water.
  - [SynthKick](./SynthKick):
    Kick Drum Synthesizer Instrument
  - [SynthSnare](./SynthSnare):
    Snare Drum Synthesizer Instrument
  - [MetalBar](./MetalBar):
    Physical model approximating the sound of a struck metal bar
  - [PluckedString](./PluckedString):
    Karplus-Strong plucked string instrument.
  - [STKBase](./STKBase):
    Superclass for STK physical models, do not use directly
  - [Clarinet](./Clarinet):
    STK Clarinet
  - [Flute](./Flute):
    STK Flute
  - [MandolinString](./MandolinString):
    STK Mandole
  - [RhodesPianoKey](./RhodesPianoKey):
    STK Rhodes Piano
  - [Shaker](./Shaker):
    STK Shaker
  - [TubularBells](./TubularBells):
    STK Tubuluar Bells
  - [VocalTract](./VocalTract):
    Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
    model of the vocal tract glottal pulse wave. The tract model is based on the
    classic Kelly-Lochbaum
    segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
    LF glottal pulse model.
  - [Synth](./Synth):
    Synth
  - [AutoPanner](./AutoPanner):
    Table-lookup panning with linear interpolation
  - [Balancer](./Balancer):
    This node outputs a version of the audio source, amplitude-modified so
    that its rms power is equal to that of the comparator audio source. Thus a
    signal that has suffered loss of power (eg., in passing through a filter
    bank) can be restored by matching it with, for instance, its own source. It
    should be noted that this modifies amplitude only; output signal is not
    altered in any other respect.
  - [DryWetMixer](./DryWetMixer):
    Balanceable Mix between two signals, usually used for a dry signal and wet signal
  - [Fader](./Fader):
    Stereo Fader.
  - [Mixer](./Mixer):
    AudioKit version of Apple's Mixer Node. Mixes a variadic list of Nodes.
  - [Panner](./Panner):
    Stereo Panner
  - [StereoFieldLimiter](./StereoFieldLimiter):
    Stereo StereoFieldLimiter
  - [NodeParameter](./NodeParameter):
    NodeParameter wraps AUParameter in a user-friendly interface and adds some AudioKit-specific functionality.
    New version for use with Parameter property wrapper.
  - [AudioPlayer](./AudioPlayer):
    Wrapper for AVAudioPlayerNode with a simplified API. The player exists in two interchangeable modes
    either playing from memory (isBuffered) or streamed from disk. Longer files are recommended to be
    played from disk. If you want seamless looping then buffer it. You can still loop from disk, but the
    loop will not be totally seamless.
  - [PhaseLockedVocoder](./PhaseLockedVocoder):
    This is a phase locked vocoder. It has the ability to play back an audio
    file loaded into an ftable like a sampler would. Unlike a typical sampler,
    mincer allows time and pitch to be controlled separately.
  - [AppleSampler](./AppleSampler):
    Sampler audio generation.
  - [PresetBuilder](./PresetBuilder):
    Builds presets for Apple sampler to read from
  - [Sampler](./Sampler):
    Sampler
  - [TimePitch](./TimePitch):
    AudioKit version of Apple's TimePitch Audio Unit
  - [VariSpeed](./VariSpeed):
    AudioKit version of Apple's VariSpeed Audio Unit
  - [Operation](./Operation):
    An Operation is a computed parameter that can be passed to other operations in the same operation node
  - [OperationEffect](./OperationEffect):
    Operation-based effect
  - [OperationGenerator](./OperationGenerator):
    Operation-based generator
  - [StereoOperation](./StereoOperation):
    Stereo version of ComputedParameter
  - [AppleSequencer](./AppleSequencer):
    Sequencer based on tried-and-true CoreAudio/MIDI Sequencing
  - [MusicTrackManager](./MusicTrackManager):
    Wrapper for internal Apple MusicTrack
  - [Sequencer](./Sequencer):
    Open-source AudioKit Sequencer
  - [SequencerTrack](./SequencerTrack):
    Audio player that loads a sample into memory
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
  - [PitchTap](./PitchTap):
    Tap to do pitch tracking on any node.
    start() will add the tap, and stop() will remove it.
  - [RawDataTap](./RawDataTap):
    Get the raw data for any node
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
  - [ShakerType](./ShakerType):
    Type of shaker to use
  - [SampleTriggerMode](./SampleTriggerMode):
    Type of triggering to use
  - [TimeSignature.TimeSignatureBottomValue](./TimeSignature_TimeSignatureBottomValue):
    Denominator of the time signature
  - [AnalysisMode](./AnalysisMode):
    Tyep of analysis
  - [StereoMode](./StereoMode):
    How to deal with stereo signals
  - [AVAudioPCMBuffer.Peak](./AVAudioPCMBuffer_Peak):
    Local maximum containing the time, frame position and  amplitude
  - [FormatConverter.Options](./FormatConverter_Options):
    The conversion options, leave any property nil to adopt the value of the input file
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
  - [AutomationCurve](./AutomationCurve):
    An automation curve (with curved segments) suitable for any time varying parameter.
    Includes functions for manipulating automation curves and conversion to linear automation ramps
    used by DSP code.
  - [Duration](./Duration):
    Container for the notion of time in sequencing
  - [NoteEventSequence](./NoteEventSequence):
    A value type for sequences.
  - [MultiChannelInputNodeTap.FileChannel](./MultiChannelInputNodeTap_FileChannel):
    a file name and its associated input channel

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
  - [Triggerable](./Triggerable):
    To allow nodes to be triggered
  - [MIDITriggerable](./MIDITriggerable):
    To allow nodes to be triggered via MIDI info
  - [Node](./Node):
    Node in an audio graph.
  - [NodeParameterType](./NodeParameterType):
    Base protocol for any type supported by @Parameter
  - [Numeric](./Numeric):
    Very simple protoocol for anything with an instrinsic floating point value.
    Allows constants to be passed into an AudioKit operation as well as other operations.
  - [ComputedParameter](./ComputedParameter):
    A computed parameter differs from a regular parameter in that it only exists within an operation
    (unlike float, doubles, and ints which have a value outside of an operation)
  - [OperationParameter](./OperationParameter):
    OperationParameters are simply arguments that can be passed into ComputedParameters
    These could be numbers (floats, doubles, ints) or other operations themselves
    Since parameters can be audio in mono or stereo format, the protocol
    requires that an OperationParameter defines method to switch between stereo and mono
  - [MultiChannelInputNodeTapDelegate](./MultiChannelInputNodeTapDelegate):
    Delegate for the Mutli-Channel Input Node Tap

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

  - [CheckError(\_:​)](./CheckError\(_:\))
  - [ExceptionCatcher(\_:​)](./ExceptionCatcher\(_:\)):
    Exception catcher
  - [fourCC(\_:​)](./fourCC\(_:\)):
    Helper function to convert codes for Audio Units
  - [loadAudioSignal(audioURL:​)](./loadAudioSignal\(audioURL:\)):
    Load the audio information from a url to an audio file
    Returns the floating point array of values, sample rate, and frame count
  - [Log(\_:​log:​type:​file:​function:​line:​)](./Log\(_:log:type:file:function:line:\)):
    Wrapper for  os\_log logging system. It currently shows filename,  function, and line number,
    but that might be removed if it shows any negative performance impact (Apple recommends against it).
  - [instantiate(generator:​)](./instantiate\(generator:\)):
    Create a generator for the given unique identifier
  - [instantiate(instrument:​)](./instantiate\(instrument:\)):
    Create an instrument for the given unique identifier
  - [instantiate(effect:​)](./instantiate\(effect:\)):
    Create an effect for the given unique identifier
  - [instantiate(mixer:​)](./instantiate\(mixer:\)):
    Create a mixer for the given unique identifier
  - [max(*:​*:​)](./max\(_:_:\)):
    Maximum of two operations
  - [max(*:​*:​)](./max\(_:_:\)):
    Maximum of an operation and a parameter
  - [max(*:​*:​)](./max\(_:_:\)):
    Maximum of an operation and a parameter
  - [min(*:​*:​)](./min\(_:_:\)):
    Minimum of two operations
  - [min(*:​*:​)](./min\(_:_:\)):
    Minimum of an operation and a parameter
  - [min(*:​*:​)](./min\(_:_:\)):
    Minimum of an operation and a parameter
  - [mixer(*:​*:​balance:​)](./mixer\(_:_:balance:\)):
    Mix together two parameters
  - [abs(\_:​)](./abs\(_:\)):
    Performs absolute value on the operation
  - [floor(\_:​)](./floor\(_:\)):
    Performs floor calculation on the operation
  - [fract(\_:​)](./fract\(_:\)):
    Returns the fractional part of the operation (as opposed to the integer part)
  - [log(\_:​)](./log\(_:\)):
    Performs natural logarithm on the operation
  - [log10(\_:​)](./log10\(_:\)):
    Performs Base 10 logarithm on the operation
  - [round(\_:​)](./round\(_:\)):
    Rounds the operation to the nearest integer
  - [ceil(\_:​)](./ceil\(_:\)):
    Upper bound of a duration, in beats

# Global Variables

  - [noteOnByte](./noteOnByte):
    Note on shortcut
  - [noteOffByte](./noteOffByte):
    Note off shortcut

# Operators

  - [~\>=](./~%3E=)
  - [~\>](./~%3E)
  - [~==](./~==)
  - [~\<=](./~%3C=)
  - [~\<](./~%3C)
  - [~\!=](./~!=)

# Extensions

  - [AUParameter](./AUParameter)
  - [AUParameterTree](./AUParameterTree)
  - [AUValue](./AUValue)
  - [AVAudioEngine](./AVAudioEngine)
  - [AVAudioFile](./AVAudioFile)
  - [AVAudioMixerNode](./AVAudioMixerNode)
  - [AVAudioNode](./AVAudioNode)
  - [AVAudioPCMBuffer](./AVAudioPCMBuffer)
  - [AVAudioTime](./AVAudioTime)
  - [AVURLAsset](./AVURLAsset)
  - [Array](./Array)
  - [AudioComponentDescription](./AudioComponentDescription)
  - [AudioUnitParameterOptions](./AudioUnitParameterOptions)
  - [Bool](./Bool)
  - [CGFloat](./CGFloat)
  - [CGRect](./CGRect)
  - [ClosedRange](./ClosedRange)
  - [Double](./Double)
  - [Int](./Int)
  - [MIDIByte](./MIDIByte)
  - [OSLog](./OSLog)
  - [ParameterAutomationPoint](./ParameterAutomationPoint)
  - [RangeReplaceableCollection](./RangeReplaceableCollection)
  - [Sequence](./Sequence)
  - [String](./String)
