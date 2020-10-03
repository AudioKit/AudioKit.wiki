# Types

  - [AmplitudeTap](./AmplitudeTap):
    Tap to do amplitude analysis on any node.
    start() will add the tap, and stop() will remove it.
  - [FFTTap](./FFTTap):
    FFT Calculation for any node
  - [PitchTap](./PitchTap):
    Tap to do pitch tracking on any node.
    start() will add the tap, and stop() will remove it.
  - [RawDataTap](./RawDataTap):
    FFT Calculation for any node
  - [AVAudioPCMBuffer.Peak](./AVAudioPCMBuffer_Peak):
    Local maximum containing the time, frame position and  amplitude
  - [FormatConverter](./FormatConverter):
    FormatConverter wraps the more complex AVFoundation and CoreAudio audio conversions in an easy to use format.
  - [FormatConverter.Options](./FormatConverter_Options):
    The conversion options, leave nil to adopt the value of the input file
  - [WaveformDataRequest](./WaveformDataRequest):
    Request to get data out of an audio file
  - [AudioUnitPropertyListener](./AudioUnitPropertyListener):
    Listener to properties in an audio unit
  - [AudioUnitBase](./AudioUnitBase):
    Base class for many AudioKit nodes
  - [AudioEngine](./AudioEngine):
    AudioKit's wrapper for AVAudioEngine
  - [AudioEngine.InputNode](./AudioEngine_InputNode):
    Input node mixer
  - [Device](./Device):
    Wrapper for audio device selection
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
  - [Settings.SessionCategory](./Settings_SessionCategory):
    Enum of available AVAudioSession Categories
  - [Settings](./Settings):
    Global settings for AudioKit
  - [Settings.BufferLength](./Settings_BufferLength):
    Enum of available buffer lengths
    from Shortest: 2 power 5 samples (32 samples = 0.7 ms @ 44100 kz)
    to Longest: 2 power 12 samples (4096 samples = 92.9 ms @ 44100 Hz)
  - [Settings.RampType](./Settings_RampType):
    Constants for ramps used in ParameterRamp, Fader, and others
  - [TableType](./TableType):
    Supported default table types
  - [Table](./Table):
    A table of values accessible as a waveform or lookup mechanism
  - [CallbackLoop](./CallbackLoop):
    Class to handle updating via CADisplayLink
  - [NodeRecorder](./NodeRecorder):
    Simple audio recorder class
  - [BluetoothMIDIButton](./BluetoothMIDIButton):
    A button that will pull up a Bluetooth MIDI menu
  - [MIDIControl](./MIDIControl):
    Common name of MIDI Control number from MIDIByte
  - [MIDICustomMetaEventType](./MIDICustomMetaEventType):
    MIDI Custom Meta Event Type
  - [MIDICustomMetaEvent](./MIDICustomMetaEvent):
    MIDI Custom Meta Event
  - [MIDIStatus](./MIDIStatus):
    MIDI Status Message
  - [MIDIStatusType](./MIDIStatusType):
    Potential MIDI Status messages
  - [MIDISystemCommand](./MIDISystemCommand):
    MIDI System Command
  - [MIDISystemCommandType](./MIDISystemCommandType):
    MIDI System Command Type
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
  - [MIDISystemRealTimeListener.SRTState](./MIDISystemRealTimeListener_SRTState):
    System real-tiem state
  - [MIDITempoListener](./MIDITempoListener):
    A AudioKit midi listener that looks at midi clock messages and calculates a BPM
  - [MIDITimeFormat](./MIDITimeFormat):
    MIDI Time Format
  - [MIDI](./MIDI):
    MIDI input and output handler
  - [MIDICallbackInstrument](./MIDICallbackInstrument):
    MIDI Instrument that triggers functions on MIDI note on/off commands
    This is used mostly with the AppleSequencer sending to a MIDIEndpointRef
    Another callback instrument, CallbackInstrument
    You will need to enable "Background Modes - Audio" in your project for this to work.
  - [EndpointInfo](./EndpointInfo):
    Information about a MIDI Endpoint
  - [MIDIEvent](./MIDIEvent):
    A container for the values that define a MIDI event
  - [MIDIFile](./MIDIFile):
    MIDI File
  - [MIDIFileChunkType](./MIDIFileChunkType):
    MIDI FIle Chunk type
  - [MIDIFileChunkEvent](./MIDIFileChunkEvent):
    MIDI File Chunk Event
  - [MIDIFileTempoTrack](./MIDIFileTempoTrack):
    MIDI File Tempo Track
  - [MIDIFileTrack](./MIDIFileTrack):
    MIDI File Track
  - [MIDIFileTrackChunk](./MIDIFileTrackChunk):
    MIDI File Track Chunk
  - [MIDINoteDuration](./MIDINoteDuration):
    MIDI Note Duration
  - [MIDIFileTrackNoteMap](./MIDIFileTrackNoteMap):
    Get the MIDI events which occur inside a MIDI track in a MIDI file
  - [MIDIInstrument](./MIDIInstrument):
    A version of Instrument specifically targeted to instruments that
    should be triggerable via MIDI or sequenced with the sequencer.
  - [MIDINode](./MIDINode):
    A version of Instrument specifically targeted to instruments that
    should be triggerable via MIDI or sequenced with the sequencer.
  - [MIDINoteData](./MIDINoteData):
    Struct holding revelant data for MusicTrackManager note events
  - [MIDIPlayer](./MIDIPlayer):
    Simple MIDI Player based on Apple's AVAudioSequencer which has limited capabilities
  - [MIDISampler](./MIDISampler):
    MIDI receiving Sampler
  - [MIDIHelper](./MIDIHelper):
    Helper functions for MIDI
  - [MIDISysExMessage](./MIDISysExMessage):
    MIDI System Exclusive Message
  - [MIDITimeout](./MIDITimeout):
    A class that performs an action block, then starts a timer that
    catches timeout conditions where a response is not received.
    Since the external caller is responsible for what constitues succes,
    they are expected to call succeed() which will prevent timeout from
    happening.
  - [MIDIVariableLengthQuantity](./MIDIVariableLengthQuantity):
    MIDI Varialbe Length Quantity
  - [CallbackInstrument](./CallbackInstrument):
    New sample-accurate version of CallbackInstrument
    Old CallbackInstrument renamed to MIDICallbackInstrument
    If you have used this before, you should be able to simply switch to MIDICallbackInstrument
  - [CallbackInstrument.InternalAU](./CallbackInstrument_InternalAU):
    Internal audio unit for callback instrument
  - [Delay](./Delay):
    AudioKit version of Apple's Delay Audio Unit
  - [StereoDelay](./StereoDelay):
    Stereo delay-line with stereo (linked dual mono) and ping-pong modes
  - [StereoDelay.InternalAU](./StereoDelay_InternalAU):
    Internal audio unit for Stereo Delay
  - [VariableDelay](./VariableDelay):
    A delay line with cubic interpolation.
  - [VariableDelay.InternalAU](./VariableDelay_InternalAU):
    Internal Audio Unit for VariableDelay
  - [BitCrusher](./BitCrusher):
    This will digitally degrade a signal.
  - [BitCrusher.InternalAU](./BitCrusher_InternalAU):
    Internal Audio Unit for BitCrusher
  - [Clipper](./Clipper):
    Clips a signal to a predefined limit, in a "soft" manner, using one of three methods.
  - [Clipper.InternalAU](./Clipper_InternalAU):
    Internal Audio Unit for Clipper
  - [Decimator](./Decimator):
    AudioKit version of Apple's Decimator Audio Unit
  - [DiodeClipper](./DiodeClipper):
    Clips a signal to a predefined limit, in a "soft" manner, using one of three
    methods.
  - [DiodeClipper.InternalAU](./DiodeClipper_InternalAU):
    Internal audio unit for diode clipper
  - [Distortion](./Distortion):
    AudioKit version of Apple's Distortion Audio Unit
  - [RingModulator](./RingModulator):
    AudioKit version of Apple's RingModulator Audio Unit
  - [TanhDistortion](./TanhDistortion):
    Distortion using a modified hyperbolic tangent function.
  - [TanhDistortion.InternalAU](./TanhDistortion_InternalAU):
    Internal Audio Unit for TanhDistortion
  - [Compressor](./Compressor):
    AudioKit version of Apple's DynamicsProcessor Audio Unit's Compression Parts
  - [DynamicRangeCompressor](./DynamicRangeCompressor):
    Dynamic range compressor from Faust
  - [DynamicRangeCompressor.InternalAU](./DynamicRangeCompressor_InternalAU):
    Internal Audio Unit for DynamicRangeCompressor
  - [DynamicsProcessor](./DynamicsProcessor):
    AudioKit version of Apple's DynamicsProcessor Audio Unit
  - [Expander](./Expander):
    AudioKit version of Apple's DynamicsProcessor Audio Unit's Expansion Components
  - [PeakLimiter](./PeakLimiter):
    AudioKit version of Apple's PeakLimiter Audio Unit
  - [AmplitudeEnvelope](./AmplitudeEnvelope):
    Triggerable classic ADSR envelope
  - [AmplitudeEnvelope.InternalAU](./AmplitudeEnvelope_InternalAU):
    Internal Audio Unit for AmplitudeEnvelope
  - [Tremolo](./Tremolo):
    Table-lookup tremolo with linear interpolation
  - [Tremolo.InternalAU](./Tremolo_InternalAU):
    Internal Audio Unit for Tremolo
  - [BandPassButterworthFilter](./BandPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [BandPassButterworthFilter.InternalAU](./BandPassButterworthFilter_InternalAU):
    Internal Audio Unit for BandPassButterworthFilter
  - [BandPassFilter](./BandPassFilter):
    AudioKit version of Apple's BandPassFilter Audio Unit
  - [BandRejectButterworthFilter](./BandRejectButterworthFilter):
    These filters are Butterworth second-order IIR filters.
    They offer an almost flat passband and very good precision and stopband attenuation.
  - [BandRejectButterworthFilter.InternalAU](./BandRejectButterworthFilter_InternalAU):
    Internal Audio Unit for BandRejectButterworthFilter
  - [DCBlock](./DCBlock):
    Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])  
    Based on work by Perry Cook.
  - [DCBlock.InternalAU](./DCBlock_InternalAU):
    Internal Audio Unit for DCBlock
  - [EqualizerFilter](./EqualizerFilter):
    A 2nd order tunable equalization filter that provides a
    peak/notch filter for building parametric/graphic equalizers.
    With gain above 1, there will be a peak at the center frequency
    with a width dependent on bandwidth. If gain is less than 1, a notch is
    formed around the center frequency.
  - [EqualizerFilter.InternalAU](./EqualizerFilter_InternalAU):
    Internal Audio Unit for EqualizerFilter
  - [FormantFilter](./FormantFilter):
    When fed with a pulse train, it will generate a series of overlapping grains.
    Overlapping will occur when 1/freq \< dec, but there is no upper limit on the number of overlaps.
  - [FormantFilter.InternalAU](./FormantFilter_InternalAU):
    Internal Audio Unit for FormantFilter
  - [HighPassButterworthFilter](./HighPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [HighPassButterworthFilter.InternalAU](./HighPassButterworthFilter_InternalAU):
    Internal Audio Unit for HighPassButterworthFilter
  - [HighPassFilter](./HighPassFilter):
    AudioKit version of Apple's HighPassFilter Audio Unit
  - [HighShelfFilter](./HighShelfFilter):
    AudioKit version of Apple's HighShelfFilter Audio Unit
  - [HighShelfParametricEqualizerFilter](./HighShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [HighShelfParametricEqualizerFilter.InternalAU](./HighShelfParametricEqualizerFilter_InternalAU):
    Internal Audio Unit for HighShelfParametricEqualizerFilter
  - [KorgLowPassFilter](./KorgLowPassFilter):
    Analogue model of the Korg 35 Lowpass Filter
  - [KorgLowPassFilter.InternalAU](./KorgLowPassFilter_InternalAU):
    Internal Audio Unit for KorgLowPassFilter
  - [LowPassButterworthFilter](./LowPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [LowPassButterworthFilter.InternalAU](./LowPassButterworthFilter_InternalAU):
    Internal Audio Unit for LowPassButterworthFilter
  - [LowPassFilter](./LowPassFilter):
    AudioKit version of Apple's LowPassFilter Audio Unit
  - [LowShelfFilter](./LowShelfFilter):
    AudioKit version of Apple's LowShelfFilter Audio Unit
  - [LowShelfParametricEqualizerFilter](./LowShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [LowShelfParametricEqualizerFilter.InternalAU](./LowShelfParametricEqualizerFilter_InternalAU):
    Internal Audio Unit for LowShelfParametricEqualizerFilter
  - [ModalResonanceFilter](./ModalResonanceFilter):
    A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
    using  passing an impulse through a combination of modal filters.
  - [ModalResonanceFilter.InternalAU](./ModalResonanceFilter_InternalAU):
    Internal Audio Unit for ModalResonanceFilter
  - [MoogLadder](./MoogLadder):
    Moog Ladder is an new digital implementation of the Moog ladder filter
    based on the work of Antti Huovilainen, described in the paper
    "Non-Linear Digital Implementation of the Moog Ladder Filter" (Proceedings of DaFX04, Univ of Napoli).
    This implementation is probably a more accurate digital representation of the original analogue filter.
  - [MoogLadder.InternalAU](./MoogLadder_InternalAU):
    Internal Audio Unit for MoogLadder
  - [ParametricEQ](./ParametricEQ):
    AudioKit version of Apple's ParametricEQ Audio Unit
  - [PeakingParametricEqualizerFilter](./PeakingParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [PeakingParametricEqualizerFilter.InternalAU](./PeakingParametricEqualizerFilter_InternalAU):
    Internal Audio Unit for PeakingParametricEqualizerFilter
  - [ResonantFilter](./ResonantFilter):
    The output for reson appears to be very hot, so take caution when using this module.
  - [ResonantFilter.InternalAU](./ResonantFilter_InternalAU):
    Internal Audio Unit for ResonantFilter
  - [RolandTB303Filter](./RolandTB303Filter):
    Emulation of the Roland TB-303 filter
  - [RolandTB303Filter.InternalAU](./RolandTB303Filter_InternalAU):
    Internal Audio Unit for RolandTB303Filter
  - [StringResonator](./StringResonator):
    StringResonator passes the input through a network composed of comb,
    low-pass and all-pass filters, similar to the one used in some versions of the
    Karplus-Strong algorithm, creating a string resonator effect. The fundamental frequency
    of the “string” is controlled by the fundamentalFrequency.  
    This operation can be used to simulate sympathetic resonances to an input signal.
  - [StringResonator.InternalAU](./StringResonator_InternalAU):
    Internal Audio Unit for StringResonator
  - [ThreePoleLowpassFilter](./ThreePoleLowpassFilter):
    3-pole (18 db/oct slope) Low-Pass filter with resonance and tanh distortion.
  - [ThreePoleLowpassFilter.InternalAU](./ThreePoleLowpassFilter_InternalAU):
    Internal Audio Unit for ThreePoleLowpassFilter
  - [ToneComplementFilter](./ToneComplementFilter):
    A complement to the AKLowPassFilter.
  - [ToneComplementFilter.InternalAU](./ToneComplementFilter_InternalAU):
    Internal Audio Unit for ToneComplementFilter
  - [ToneFilter](./ToneFilter):
    A first-order recursive low-pass filter with variable frequency response.
  - [ToneFilter.InternalAU](./ToneFilter_InternalAU):
    Internal Audio Unit for ToneFilter
  - [AutoWah](./AutoWah):
    An automatic wah effect, ported from Guitarix via Faust.
  - [AutoWah.InternalAU](./AutoWah_InternalAU):
    Internal Audio Unit for AutoWah
  - [DynaRageCompressor](./DynaRageCompressor):
    DynaRage Tube Compressor | Based on DynaRage Tube Compressor RE for Reason
    by Devoloop Srls
  - [DynaRageCompressor.InternalAU](./DynaRageCompressor_InternalAU):
    Internal audio unit for DynaRageCompressor
  - [RhinoGuitarProcessor](./RhinoGuitarProcessor):
    Guitar head and cab simulator.
  - [RhinoGuitarProcessor.InternalAU](./RhinoGuitarProcessor_InternalAU):
    Internal audio unit for Rhino Guitar Processor
  - [Chorus](./Chorus):
    Shane's Chorus
  - [Chorus.InternalAU](./Chorus_InternalAU):
    Internal audio unit for Chorus
  - [Flanger](./Flanger):
    Stereo Flanger
  - [Flanger.InternalAU](./Flanger_InternalAU):
    Internal audio unit for flanger
  - [Phaser](./Phaser):
    This is a stereo phaser, generated from Faust code taken from the Guitarix project.
  - [Phaser.InternalAU](./Phaser_InternalAU):
    Internal Audio Unit for Phaser
  - [PitchShifter](./PitchShifter):
    Faust-based pitch shfiter
  - [PitchShifter.InternalAU](./PitchShifter_InternalAU):
    Internal Audio Unit for PitchShifter
  - [ChowningReverb](./ChowningReverb):
    This is was built using the JC reverb implentation found in FAUST.
    According to the source code, the specifications for this implementation were
    found on an old SAIL DART backup tape.
  - [ChowningReverb.InternalAU](./ChowningReverb_InternalAU):
    Internal Audio Unit for ChowningReverb
  - [CombFilterReverb](./CombFilterReverb):
    This filter reiterates input with an echo density determined by loopDuration.
    The attenuation rate is independent and is determined by reverbDuration, the
    reverberation duration (defined as the time in seconds for a signal to decay to 1/1000,
    or 60dB down from its original amplitude). Output from a comb filter will appear
    only after loopDuration seconds.
  - [CombFilterReverb.InternalAU](./CombFilterReverb_InternalAU):
    Internal Audio Unit for CombFilterReverb
  - [Convolution](./Convolution):
    This module will perform partitioned convolution on an input signal using an
    ftable as an impulse response.
  - [Convolution.InternalAU](./Convolution_InternalAU):
    Internal audio unit for convolution
  - [CostelloReverb](./CostelloReverb):
    8 delay line stereo FDN reverb, with feedback matrix based upon physical
    modeling scattering junction of 8 lossless waveguides of equal characteristic impedance.
  - [CostelloReverb.InternalAU](./CostelloReverb_InternalAU):
    Internal Audio Unit for CostelloReverb
  - [FlatFrequencyResponseReverb](./FlatFrequencyResponseReverb):
    This filter reiterates the input with an echo density determined by loop time. The attenuation rate is
    independent and is determined by the reverberation time (defined as the time in seconds for a signal to
    decay to 1/1000, or 60dB down from its original amplitude).  Output will begin to appear immediately.
  - [FlatFrequencyResponseReverb.InternalAU](./FlatFrequencyResponseReverb_InternalAU):
    Internal Audio Unit for FlatFrequencyResponseReverb
  - [Reverb](./Reverb):
    AudioKit version of Apple's Reverb Audio Unit
  - [Reverb2](./Reverb2):
    AudioKit version of Apple's Reverb2 Audio Unit
  - [ZitaReverb](./ZitaReverb):
    8 FDN stereo zitareverb algorithm, imported from Faust.
  - [ZitaReverb.InternalAU](./ZitaReverb_InternalAU):
    Internal Audio Unit for ZitaReverb
  - [BrownianNoise](./BrownianNoise):
    Brownian noise generator
  - [BrownianNoise.InternalAU](./BrownianNoise_InternalAU):
    Internal Audio Unit for BrownianNoise
  - [PinkNoise](./PinkNoise):
    Faust-based pink noise generator
  - [PinkNoise.InternalAU](./PinkNoise_InternalAU):
    Internal Audio Unit for PinkNoise
  - [WhiteNoise](./WhiteNoise):
    White noise generator
  - [WhiteNoise.InternalAU](./WhiteNoise_InternalAU):
    Internal Audio Unit for WhiteNoise
  - [FMOscillator](./FMOscillator):
    Classic FM Synthesis audio generation.
  - [FMOscillator.InternalAU](./FMOscillator_InternalAU):
    Internal Audio Unit for FMOscillator
  - [MorphingOscillator](./MorphingOscillator):
    This is an oscillator with linear interpolation that is capable of morphing
    between an arbitrary number of wavetables.
  - [MorphingOscillator.InternalAU](./MorphingOscillator_InternalAU):
    Internal Audio Unit for MorphingOscillator
  - [Oscillator](./Oscillator):
    Reads from the table sequentially and repeatedly at given frequency.
    Linear interpolation is applied for table look up from internal phase values.
  - [Oscillator.InternalAU](./Oscillator_InternalAU):
    Internal Audio Unit for Oscillator
  - [PWMOscillator](./PWMOscillator):
    Casio-style phase distortion with "pivot point" on the X axis This module is
    designed to emulate the classic phase distortion synthesis technique. From
    the mid 90's. The technique reads the first and second halves of the ftbl at
    different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [PWMOscillator.InternalAU](./PWMOscillator_InternalAU):
    Internal Audio Unit for PWMOscillator
  - [PhaseDistortionOscillator](./PhaseDistortionOscillator):
    Casio-style phase distortion with "pivot point" on the X axis
    This module is designed to emulate the classic phase distortion synthesis technique.
    From the mid 90's. The technique reads the first and second halves of the ftbl
    at different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [PhaseDistortionOscillator.InternalAU](./PhaseDistortionOscillator_InternalAU):
    Internal Audio Unit for PhaseDistortionOscillator
  - [Clarinet](./Clarinet):
    STK Clarinet
  - [Clarinet.InternalAU](./Clarinet_InternalAU):
    INternal audio unti for clarinet
  - [Drip](./Drip):
    Physical model of the sound of dripping water.
    When triggered, it will produce a droplet of water.
  - [Drip.InternalAU](./Drip_InternalAU):
    Internal Audio Unit for Drip
  - [SynthKick](./SynthKick):
    Kick Drum Synthesizer Instrument
  - [SynthSnare](./SynthSnare):
    Snare Drum Synthesizer Instrument
  - [Flute](./Flute):
    STK Flute
  - [Flute.InternalAU](./Flute_InternalAU):
    Internal audio unit for flute
  - [MandolinString](./MandolinString):
    STK Mandolin
  - [MandolinString.InternalAU](./MandolinString_InternalAU):
    Internal audio unit for mandolin string
  - [MetalBar](./MetalBar):
    Physical model approximating the sound of a struck metal bar
    TODO This node needs to have tests
  - [MetalBar.InternalAU](./MetalBar_InternalAU):
    Internal Audio Unit for MetalBar
  - [PluckedString](./PluckedString):
    Karplus-Strong plucked string instrument.
    TODO This node needs tests
  - [PluckedString.InternalAU](./PluckedString_InternalAU):
    Internal Audio Unit for PluckedString
  - [RhodesPianoKey](./RhodesPianoKey):
    STK RhodesPiano
  - [RhodesPianoKey.InternalAU](./RhodesPianoKey_InternalAU):
    Internal audio unit for Rhodes piano key
  - [ShakerType](./ShakerType):
    Type of shaker to use
  - [Shaker](./Shaker):
    STK Shaker
  - [Shaker.InternalAU](./Shaker_InternalAU):
    Internal audio unti for shaker
  - [TubularBells](./TubularBells):
    STK TubularBells
  - [TubularBells.InternalAU](./TubularBells_InternalAU):
    Internal audio unit type for tubular bells
  - [VocalTract](./VocalTract):
    Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
    model of the vocal tract glottal pulse wave. The tract model is based on the
    classic Kelly-Lochbaum
    segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
    LF glottal pulse model.
  - [VocalTract.InternalAU](./VocalTract_InternalAU):
    Internal Audio Unit for VocalTract
  - [Synth](./Synth):
    Synth
  - [SynthAudioUnit](./SynthAudioUnit):
    Synth Audio Unit - should be converted to an InternalAU
  - [AutoPanner](./AutoPanner):
    Table-lookup panning with linear interpolation
  - [AutoPanner.InternalAU](./AutoPanner_InternalAU):
    Internal audio unit for AutoPanner
  - [Balancer](./Balancer):
    This node outputs a version of the audio source, amplitude-modified so
    that its rms power is equal to that of the comparator audio source. Thus a
    signal that has suffered loss of power (eg., in passing through a filter
    bank) can be restored by matching it with, for instance, its own source. It
    should be noted that this modifies amplitude only; output signal is not
    altered in any other respect.
  - [Balancer.InternalAU](./Balancer_InternalAU):
    Internal audio unit for the balancer
  - [DryWetMixer](./DryWetMixer):
    Balanceable Mix between two signals, usually used for a dry signal and wet signal
  - [DryWetMixer.InternalAU](./DryWetMixer_InternalAU):
    Internal audio unit for dry wet mixer
  - [Fader](./Fader):
    Stereo Fader.
  - [Fader.InternalAU](./Fader_InternalAU):
    Internal audio unit for fader
  - [Mixer](./Mixer):
    AudioKit version of Apple's Mixer Node. Mixes a varaiadic list of Nodes.
  - [Panner](./Panner):
    Stereo Panner
  - [Panner.InternalAU](./Panner_InternalAU):
    Internal Audio Unit for Panner
  - [StereoFieldLimiter](./StereoFieldLimiter):
    Stereo StereoFieldLimiter
  - [StereoFieldLimiter.InternalAU](./StereoFieldLimiter_InternalAU):
    Internal audio unit for stereo field limiter
  - [Node](./Node):
    AudioKIt connection point
  - [PolyphonicNode](./PolyphonicNode):
    Bare bones implementation of Polyphonic protocol
  - [NodeParameterDef](./NodeParameterDef):
    Definition or specification of a node parameter
  - [NodeParameter](./NodeParameter):
    NodeParameter wraps AUParameter in a user-friendly interface and adds some AudioKit-specific functionality.
    New version for use with Parameter property wrapper.
  - [Parameter](./Parameter):
    Wraps NodeParameter so we can easily assign values to it.
  - [AudioPlayer](./AudioPlayer):
    Wrapper for AVAudioPlayerNode.
  - [PhaseLockedVocoder](./PhaseLockedVocoder):
    This is a phase locked vocoder. It has the ability to play back an audio
    file loaded into an ftable like a sampler would. Unlike a typical sampler,
    mincer allows time and pitch to be controlled separately.
  - [PhaseLockedVocoder.InternalAU](./PhaseLockedVocoder_InternalAU):
    Internal audio unit for phase locked vocoder
  - [AppleSampler](./AppleSampler):
    Sampler audio generation.
  - [PresetBuilder](./PresetBuilder):
    Builds presets for Apple sampler to read from
  - [SampleTriggerMode](./SampleTriggerMode):
    Type of triggering to use
  - [Sampler](./Sampler):
    Sampler
  - [SamplerAudioUnit](./SamplerAudioUnit):
    Sampler's Audio Unit - not yet converted to an internal AU
  - [TimePitch](./TimePitch):
    AudioKit version of Apple's TimePitch Audio Unit
  - [VariSpeed](./VariSpeed):
    AudioKit version of Apple's VariSpeed Audio Unit
  - [Operation](./Operation):
    An Operation is a computed parameter that can be passed to other operations in the same operation node
  - [OperationEffect](./OperationEffect):
    Operation-based effect
  - [OperationEffect.InternalAU](./OperationEffect_InternalAU):
    Internal Audio Unit for Operation Effect
  - [OperationGenerator](./OperationGenerator):
    Operation-based generator
  - [OperationGenerator.InternalAU](./OperationGenerator_InternalAU):
    Internal audio unit for Operation Generator
  - [StereoOperation](./StereoOperation):
    Stereo version of ComputedParameter
  - [AppleSequencer](./AppleSequencer):
    Sequencer based on tried-and-true CoreAudio/MIDI Sequencing
  - [AppleMIDIEvent](./AppleMIDIEvent):
    Apple MIDI Event
  - [MIDIProgramChangeEvent](./MIDIProgramChangeEvent):
    MIDI Program Change Event
  - [MusicTrackManager](./MusicTrackManager):
    Wrapper for internal Apple MusicTrack
  - [TimeSignature](./TimeSignature):
    Time Signature
  - [TimeSignature.TimeSignatureBottomValue](./TimeSignature_TimeSignatureBottomValue):
    Denominator of the time signature
  - [AutomationCurve](./AutomationCurve):
    An automation curve (with curved segments) suitable for any time varying parameter.
    Includes functions for manipulating automation curves and conversion to linear automation ramps
    used by DSP code.
  - [Duration](./Duration):
    Container for the notion of time in sequencing
  - [NoteEventSequence](./NoteEventSequence):
    A value type for sequences.
  - [Sequencer](./Sequencer):
    Open-source AudioKit Sequencer
  - [SequencerTrack](./SequencerTrack):
    Audio player that loads a sample into memory
  - [ADSRView](./ADSRView):
    A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)
  - [ADSRView](./ADSRView):
    A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)
  - [KeyboardView](./KeyboardView):
    Clickable keyboard mainly used for AudioKit playgrounds
  - [KeyboardView](./KeyboardView):
    View that displays a piano keyboard
  - [MIDITrackView](./MIDITrackView):
    Display a MIDI Sequence in a track
  - [MultitouchGestureRecognizer](./MultitouchGestureRecognizer):
    `UIGestureRecognizer` subclass which tracks the state of individual touches.
  - [MultitouchGestureRecognizer.Mode](./MultitouchGestureRecognizer_Mode):
    Denotes the way the list of touches is managed.
  - [MultitouchGestureRecognizer.MultitouchState](./MultitouchGestureRecognizer_MultitouchState):
    The current gesture recognizer state, as it pertains to the `sustain` setting.
  - [NodeFFTPlot](./NodeFFTPlot):
    Plot the FFT output from any node in an signal processing graph
  - [NodeOutputPlot](./NodeOutputPlot):
    Plot the output from any node in an signal processing graph
  - [TableView](./TableView):
    Displays the values in the table into a nice graph
  - [TableView](./TableView):
    Displays the values in the table into a nice graph
  - [Waveform](./Waveform):
    Container CALayer based class for multiple CAWaveformLayers
  - [WaveformLayer](./WaveformLayer):
    A CAShapeLayer rendering of a mono waveform. Can be updated on any thread.

# Protocols

  - [AudioUnitContainer](./AudioUnitContainer):
    Protocol for AudioKit nodes that have their own internal audio unit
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
  - [Polyphonic](./Polyphonic):
    Protocol for responding to play and stop of MIDI notes
  - [Tappable](./Tappable):
    Protocol to allow nodes to be tapped using AudioKit's tapping system (not AVAudioEngine's installTap)
  - [Toggleable](./Toggleable):
    Protocol for dictating that a node can be in a started or stopped state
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
  - [KeyboardDelegate](./KeyboardDelegate):
    Delegate for keyboard events
  - [MultitouchGestureRecognizerDelegate](./MultitouchGestureRecognizerDelegate):
    Extension of `UIGestureRecognizerDelegate` which allows the delegate to receive messages relating to
    individual touches. The `delegate` property can be set to a class
    implementing `MultitouchGestureRecognizerDelegate` and it will receive these messages.

# Operators

  - [+(left:​right:​)](./+\(left:right:\)):
    Addition
  - [+(left:​right:​)](./+\(left:right:\)):
    Addition
  - [-(left:​right:​)](./-\(left:right:\)):
    Subtraction
  - [-(left:​right:​)](./-\(left:right:\)):
    Subtraction
  - [~==(left:​right:​)](./~==\(left:right:\)):
    Approximate equality
  - [~\!=(left:​right:​)](./~!=\(left:right:\)):
    Approximate inequality
  - [~\<=(left:​right:​)](./~%3C=\(left:right:\)):
    Approximate less than or equal to
  - [~\>=(left:​right:​)](./~%3E=\(left:right:\)):
    Approximate greater than or equal to
  - [~\<(left:​right:​)](./~%3C\(left:right:\)):
    Approximate less than
  - [~\>(left:​right:​)](./~%3E\(left:right:\)):
    Approximate greater than
  - [❗️(a:​)](./%E2%9D%97%EF%B8%8F\(a:\)):
    Negative logic can be confusing, so we draw special attention to those cases
  - [+(left:​right:​)](./+\(left:right:\)):
    Helper function for addition
  - [/(numerator:​denominator:​)](.//\(numerator:denominator:\)):
    Helper function for Division
  - [/(numerator:​denominator:​)](.//\(numerator:denominator:\)):
    Helper function for Division
  - [\*(left:​right:​)](./*\(left:right:\)):
    Helper function for Multiplication
  - [\*(left:​right:​)](./*\(left:right:\)):
    Helper function for Multiplication
  - [\*(left:​right:​)](./*\(left:right:\)):
    Helper function for Multiplication
  - [-(left:​right:​)](./-\(left:right:\)):
    Helper function for Subtraction
  - [-(first:​second:​)](./-\(first:second:\)):
    Helper function for subtraction
  - [-(x:​)](./-\(x:\)):
    Negation
  - [-(x:​)](./-\(x:\)):
    Negation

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
  - [ADSRCallback](./ADSRCallback):
    Call back for values for attack, decay, sustain, and release parameters

# Global Functions

  - [CheckError(\_:​)](./CheckError\(_:\))
  - [fourCC(\_:​)](./fourCC\(_:\)):
    Helper function to convert codes for Audio Units
  - [ExceptionCatcher(\_:​)](./ExceptionCatcher\(_:\)):
    Exception catcher
  - [Log(\_:​log:​type:​file:​function:​line:​)](./Log\(_:log:type:file:function:line:\)):
    Wrapper for  os\_log logging system. It currently shows filename,  function, and line number,
    but that might be removed if it shows any negative performance impact (Apple recommends against it).
  - [audition(\_:​)](./audition\(_:\)):
    Audition a buffer, especially useful in AudioKit testing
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
