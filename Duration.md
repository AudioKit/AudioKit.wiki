# Duration

Container for the notion of time in sequencing

``` swift
public struct Duration: CustomStringConvertible, Comparable 
```

## Inheritance

`Comparable`, `CustomStringConvertible`

## Initializers

### `init(samples:sampleRate:tempo:)`

Initialize with samples

``` swift
public init(samples: Int, sampleRate: Double = Settings.sampleRate, tempo: BPM = 60) 
```

#### Parameters

  - samples: Number of samples
  - sampleRate: Sample rate in samples per second

### `init(beats:tempo:)`

Initialize from a beat perspective

``` swift
public init(beats: Double, tempo: BPM = 60) 
```

#### Parameters

  - beats: Duration in beats
  - tempo: Durations per minute

### `init(seconds:sampleRate:tempo:)`

Initialize from a normal time perspective

``` swift
public init(seconds: Double, sampleRate: Double = Settings.sampleRate, tempo: BPM = 60) 
```

#### Parameters

  - seconds: Duration in seconds
  - sampleRate: Samples per second

## Properties

### `beats`

Duration in beats

``` swift
public var beats: Double
```

### `sampleRate`

Samples per second

``` swift
public var sampleRate: Double = Settings.sampleRate
```

### `tempo`

Tempo in BPM (beats per minute)

``` swift
public var tempo: BPM = 60.0
```

### `samples`

While samples is the most accurate, they blow up too fast, so using beat as standard

``` swift
public var samples: Int 
```

### `seconds`

Regular time measurement

``` swift
public var seconds: Double 
```

### `minutes`

Useful for math using tempo in BPM (beats per minute)

``` swift
public var minutes: Double 
```

### `musicTimeStamp`

Music time stamp for the duration in beats

``` swift
public var musicTimeStamp: MusicTimeStamp 
```

### `description`

Pretty printout

``` swift
public var description: String 
```

## Operators

### `+=`

Add to a duration

``` swift
public static func += (lhs: inout Duration, rhs: Duration) 
```

#### Parameters

  - lhs: Starting duration
  - rhs: Amount to add

### `-=`

Subtract from a duration

``` swift
public static func -= (lhs: inout Duration, rhs: Duration) 
```

#### Parameters

  - lhs: Starting duration
  - rhs: Amount to subtract

### `==`

Duration equality

``` swift
public static func == (lhs: Duration, rhs: Duration) -> Bool 
```

#### Parameters

  - lhs: One duration
  - rhs: Another duration

### `<`

Duration less than

``` swift
public static func < (lhs: Duration, rhs: Duration) -> Bool 
```

#### Parameters

  - lhs: One duration
  - rhs: Another duration

### `+`

Adding durations

``` swift
public static func + (lhs: Duration, rhs: Duration) -> Duration 
```

#### Parameters

  - lhs: One duration
  - rhs: Another duration

### `-`

Subtracting durations

``` swift
public static func - (lhs: Duration, rhs: Duration) -> Duration 
```

#### Parameters

  - lhs: One duration
  - rhs: Another duration

### `%`

Modulus of the duration's beats

``` swift
public static func % (lhs: Duration, rhs: Duration) -> Duration 
```

#### Parameters

  - lhs: One duration
  - rhs: Another duration
