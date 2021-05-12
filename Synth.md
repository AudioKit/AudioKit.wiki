# Synth

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Synth

``` swift
public class Synth: Node 
```

</dd>
</dl>

## Inheritance

[`Node`](./Node)

## Initializers

### `init(masterVolume:pitchBend:vibratoDepth:filterCutoff:filterStrength:filterResonance:attackDuration:decayDuration:sustainLevel:releaseDuration:filterEnable:filterAttackDuration:filterDecayDuration:filterSustainLevel:filterReleaseDuration:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize this synth node

``` swift
public init(
        masterVolume: AUValue = masterVolumeDef.defaultValue,
        pitchBend: AUValue = pitchBendDef.defaultValue,
        vibratoDepth: AUValue = vibratoDepthDef.defaultValue,
        filterCutoff: AUValue = filterCutoffDef.defaultValue,
        filterStrength: AUValue = filterStrengthDef.defaultValue,
        filterResonance: AUValue = filterResonanceDef.defaultValue,
        attackDuration: AUValue = attackDurationDef.defaultValue,
        decayDuration: AUValue = decayDurationDef.defaultValue,
        sustainLevel: AUValue = sustainLevelDef.defaultValue,
        releaseDuration: AUValue = releaseDurationDef.defaultValue,
        filterEnable: Bool = false,
        filterAttackDuration: AUValue = filterAttackDurationDef.defaultValue,
        filterDecayDuration: AUValue = filterDecayDurationDef.defaultValue,
        filterSustainLevel: AUValue = filterSustainLevelDef.defaultValue,
        filterReleaseDuration: AUValue = filterReleaseDurationDef.defaultValue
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

</dd>
</dl>

## Properties

### `connections`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Connected nodes

``` swift
public var connections: [Node] 
```

</dd>
</dl>

### `avAudioNode`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

</dd>
</dl>

### `masterVolumeDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for master volume

``` swift
public static let masterVolumeDef 
```

</dd>
</dl>

### `masterVolume`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Master Volume (fraction)

``` swift
@Parameter(masterVolumeDef) public var masterVolume: AUValue
```

</dd>
</dl>

### `pitchBendDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for pitchBend

``` swift
public static let pitchBendDef 
```

</dd>
</dl>

### `pitchBend`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Pitch offset (semitones)

``` swift
@Parameter(pitchBendDef) public var pitchBend: AUValue
```

</dd>
</dl>

### `vibratoDepthDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for vibratoDepth

``` swift
public static let vibratoDepthDef 
```

</dd>
</dl>

### `vibratoDepth`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Vibrato amount (semitones)

``` swift
@Parameter(vibratoDepthDef) public var vibratoDepth: AUValue
```

</dd>
</dl>

### `filterCutoffDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterCutoff

``` swift
public static let filterCutoffDef 
```

</dd>
</dl>

### `filterCutoff`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter cutoff (harmonic ratio)

``` swift
@Parameter(filterCutoffDef) public var filterCutoff: AUValue
```

</dd>
</dl>

### `filterStrengthDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterStrength

``` swift
public static let filterStrengthDef 
```

</dd>
</dl>

### `filterStrength`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

filterStrength

``` swift
@Parameter(filterStrengthDef) public var filterStrength: AUValue
```

</dd>
</dl>

### `filterResonanceDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterResonance

``` swift
public static let filterResonanceDef 
```

</dd>
</dl>

### `filterResonance`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter resonance (dB)

``` swift
@Parameter(filterResonanceDef) public var filterResonance: AUValue
```

</dd>
</dl>

### `attackDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

</dd>
</dl>

### `attackDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Amplitude attack duration (seconds)

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

</dd>
</dl>

### `decayDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

</dd>
</dl>

### `decayDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Amplitude decay duration (seconds)

``` swift
@Parameter(decayDurationDef) public var decayDuration: AUValue
```

</dd>
</dl>

### `sustainLevelDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for sustainLevel

``` swift
public static let sustainLevelDef 
```

</dd>
</dl>

### `sustainLevel`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Amplitude sustain level (fraction)

``` swift
@Parameter(sustainLevelDef) public var sustainLevel: AUValue
```

</dd>
</dl>

### `releaseDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

</dd>
</dl>

### `releaseDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Amplitude release duration (seconds)

``` swift
@Parameter(releaseDurationDef) public var releaseDuration: AUValue
```

</dd>
</dl>

### `filterAttackDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterAttackDuration

``` swift
public static let filterAttackDurationDef 
```

</dd>
</dl>

### `filterAttackDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter Amplitude attack duration (seconds)

``` swift
@Parameter(filterAttackDurationDef) public var filterAttackDuration: AUValue
```

</dd>
</dl>

### `filterDecayDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterDecayDuration

``` swift
public static let filterDecayDurationDef 
```

</dd>
</dl>

### `filterDecayDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter Amplitude decay duration (seconds)

``` swift
@Parameter(filterDecayDurationDef) public var filterDecayDuration: AUValue
```

</dd>
</dl>

### `filterSustainLevelDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterSustainLevel

``` swift
public static let filterSustainLevelDef 
```

</dd>
</dl>

### `filterSustainLevel`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter Amplitude sustain level (fraction)

``` swift
@Parameter(filterSustainLevelDef) public var filterSustainLevel: AUValue
```

</dd>
</dl>

### `filterReleaseDurationDef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Specification details for filterReleaseDuration

``` swift
public static let filterReleaseDurationDef 
```

</dd>
</dl>

### `filterReleaseDuration`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Filter Amplitude release duration (seconds)

``` swift
@Parameter(filterReleaseDurationDef) public var filterReleaseDuration: AUValue
```

</dd>
</dl>

## Methods

### `play(noteNumber:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Play a note on the synth

``` swift
public func play(noteNumber: MIDINoteNumber,
                     velocity: MIDIVelocity,
                     channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel

</dd>
</dl>

### `stop(noteNumber:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop a note

``` swift
public func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - channel: MIDI Channel

</dd>
</dl>
