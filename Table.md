# Table

A table of values accessible as a waveform or lookup mechanism

``` swift
public class Table: MutableCollection 
```

## Inheritance

`MutableCollection`, `RandomAccessCollection`

## Nested Type Aliases

### `Index`

Index by an integer

``` swift
public typealias Index = Int
```

### `IndexDistance`

Index distance, or count

``` swift
public typealias IndexDistance = Int
```

### `Element`

This is a collection of floats

``` swift
public typealias Element = Float
```

### `SubSequence`

Subsequencable into slices

``` swift
public typealias SubSequence = ArraySlice<Element>
```

### `Indices`

Indices for our elements

``` swift
public typealias Indices = Array<Element>.Indices
```

## Initializers

### `init(_:phase:count:)`

Initialize and set up the default table

``` swift
public init(_ type: TableType = .sine,
                phase: Float = 0,
                count: IndexDistance = 4_096) 
```

#### Parameters

  - type: TableType of the new table
  - phase: Phase offset
  - count: Size of the table (multiple of 2)

### `init(_:phase:)`

Create table from an array of Element

``` swift
public init(_ content: [Element], phase: Float = 0) 
```

#### Parameters

  - content: Array of elemnts
  - phase: Offset

### `init?(file:)`

Create table from first channel of audio file

``` swift
public convenience init?(file: AVAudioFile) 
```

#### Parameters

  - file: audio file to use as source data

### `init?(url:)`

Create an Table with the contents of a pcmFormatFloat32 file.
This method is intended for wavetables (i.e., 2048 or 4096 samples), not large audio files.
Parameters:​

``` swift
public convenience init?(url: URL) throws 
```

  - url: URL to the file

## Properties

### `content`

Array of elements

``` swift
public internal(set) var content 
```

### `phase`

Phase of the table

``` swift
public var phase: Float 
```

### `startIndex`

Start point

``` swift
public var startIndex: Index 
```

### `endIndex`

End point

``` swift
public var endIndex: Index 
```

### `count`

Number of elements

``` swift
public var count: IndexDistance 
```

### `phaseOffset`

Offset of the phase

``` swift
public var phaseOffset: Int 
```

## Methods

### `harmonicPitchRange(rootFrequency:octaveStepSize:)`

This method will start at rootFrequency \* octave, walk up by octaveStepSize, and halt before reaching nyquist.
This method outputs an array where each entry is a tuple of frequency and the maximum number of harmonics.
This method is "pitch"-based, which is not the only way to distribute harmonics.

``` swift
public class func harmonicPitchRange(rootFrequency: Double = 8.175_798_915_643_75,
                                         octaveStepSize: Double = 1) -> [(Double, Int)] 
```

Parameters:

  - rootFrequency: the lowest frequency wavetable.  8.17579891564375 corresponds to C0, or nn = 0

  - octaveStepSize: fractions of an octave (i.e., 1).

Example Output:
\[(8.1787833827893177, 2696),
(16.357566765578635, 1348),
(32.715133531157271, 674),
(65.430267062314542, 337),
(131.25, 168),
(262.5, 84),
(525.0, 42),
(1050.0, 21),
(2205.0, 10),
(4410.0, 5),
(11025.0, 2), (22050.0, 1)\]
Harmonic Pitch Range for given root frequency and octave step size

#### Parameters

  - rootFrequency: Root frequency in Hertz
  - octaveStepSize: Octave step size as a multiplier, default 1.

#### Returns

Array of frequencies and the associated maximum harmonic value

### `harmonicFrequencyRange(f0:f1:wavetableCount:)`

This method will start at rootFrequency \* octave, walk up by octaveStepSize, and halt before reaching nyquist.
This method outputs an array where each entry is a tuple of frequency and the maximum number of harmonics.
This method is "pitch"-based, which may not be the best way to distribute harmonics.

``` swift
public class func harmonicFrequencyRange(f0: Double = 130.812_782_650_3,
                                             f1: Double = 2_093.004_522_404_8,
                                             wavetableCount: Int = 12) -> [(Double, Int)] 
```

The design is to create wavetables with the most harmonics for frequencies LESS THAN the frequency of the table.
ASSUME a nyquist 1 harmonic table.  Allows the harmonic distribution to not consider the outlier.
Parameters:

  - f0: the lowest frequency wavetable.  130.8127826503 corresponds to C-1, or nn = 48

  - f1: the highest frequency wavetable.  2093.0045224048 corresponds to C6, or nn = 96

  - wavetableCount: The number of wavetables from which to interpolate from f0 to f1

### `sawtooth(harmonicCount:clear:)`

Set table values to sum of sines approximating a sawtooth with harmonicCount harmonics.
Parameters:​

``` swift
public func sawtooth(harmonicCount: Int = 1_024, clear: Bool = true) 
```

  - harmonicCount: the number of harmonics to synthesize

  - clear: will clear the table first

### `square(harmonicCount:clear:)`

Set table values to sum of sines approximating a square with harmonicCount harmonics.
Parameters:​

``` swift
public func square(harmonicCount: Int = 1_024, clear: Bool = true) 
```

  - harmonicCount: the number of harmonics to synthesize

  - clear: will clear the table first

### `triangle(harmonicCount:clear:)`

Set table values to sum of sines approximating a triangle with harmonicCount harmonics.
Parameters:​

``` swift
public func triangle(harmonicCount: Int = 1_024, clear: Bool = true) 
```

  - harmonicCount: the number of harmonics to synthesize

  - clear: will clear the table first

### `pwm(harmonicCount:period:)`

Set table values to sum of sines approximating a pulse width of period with harmonicCount harmonics.
Due to DC component, and scaling/normalizing, a "clear" parameter is not provided.
Parameters:​

``` swift
public func pwm(harmonicCount: Int = 1_024, period: Float = 1 / 8) 
```

  - harmonicCount: the number of harmonics to synthesize

  - period: float on (0,1) for the range above 0

### `minMax()`

returns a tuple with min, max, absMax

``` swift
public func minMax() -> (min: Float, max: Float, absMax: Float) 
```

### `normalize()`

In-place normalize

``` swift
public func normalize() 
```

### `reverse()`

In-place reverse samples

``` swift
public func reverse() 
```

### `invert()`

In-place invert samples

``` swift
public func invert() 
```

### `msd(t:)`

compare self with t, return mean-squared distance.

``` swift
public func msd(t: Table) -> Element 
```

### `createInterpolatedTables(inputTables:numberOfDesiredTables:)`

Create an array of a specified number of tables by interpolating between the inputted array of tables
Parameters:​

``` swift
@available(macOS 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *)
    public class func createInterpolatedTables(inputTables: [Table], numberOfDesiredTables: Int = 256) -> [Table] 
```

  - inputTables: tables to be interpolated between

  - numberOfDesiredTables: total number of tables in resulting array

### `downSampleTables(inputTables:to:)`

Takes an array of tables and resamples each table to have a lesser number of samples.
Returns an array of downsampled tables

``` swift
public class func downSampleTables(inputTables: [Table], to sampleCount: Int = 64) -> [Table] 
```

Parameters:

  - inputTables: array of tables - which we can assume have a large sample count

  - sampleCount: the number of floating point values to which we will downsample each Table array count

### `chopAudioToTables(signal:tableLength:)`

Takes a large array of floating point values and splits them up into an array of Tables.
Returns an array of tables
If there are extra samples at the end of the signal that are less than tableLength, they are ommitted.

``` swift
public class func chopAudioToTables(signal: [Float], tableLength: Int = 2_048) -> [Table] 
```

Parameters:

  - signal: large array of floating point values

  - tableLength: number of floating point values to be stored per table

### `createWavetableArray(_:tableLength:)`

Creates an array of tables from a url to an audio file

``` swift
@available(macOS 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *)
    public class func createWavetableArray(_ url: URL, tableLength: Int = 2_048) -> [Table]? 
```

Parameters:

  - url: URL to audio file

  - tableLength: number of floating point value samples per table (Default: 2048)

### `index(before:)`

Index before

``` swift
@inline(__always)
    public func index(before i: Index) -> Index 
```

#### Parameters

  - i: current index

### `index(after:)`

Index after

``` swift
@inline(__always)
    public func index(after i: Index) -> Index 
```

#### Parameters

  - i: current index

### `index(_:offsetBy:)`

Index offset from current index

``` swift
@inline(__always)
    public func index(_ i: Index, offsetBy n: IndexDistance) -> Index 
```

#### Parameters

  - i: current index
  - n: offset idstance

### `formIndex(after:)`

Form index after current index

``` swift
@inline(__always)
    public func formIndex(after i: inout Index) 
```

#### Parameters

  - i: current index

### `distance(from:to:)`

Calculate distance from start to end indices

``` swift
@inline(__always)
    public func distance(from start: Index, to end: Index) -> IndexDistance 
```

#### Parameters

  - start: start index
  - end: end index
