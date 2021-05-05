# Extensions on AVAudioTime

## Methods

### `extrapolateTimeShimmed(fromAnchor:)`

AVAudioTime.extrapolateTime fails for host time valid times, use
extrapolateTimeShimmed instead. https:​//bugreport.apple.com/web/?problemID=34249528

``` swift
public func extrapolateTimeShimmed(fromAnchor anchorTime: AVAudioTime) -> AVAudioTime 
```

#### Parameters

  - anchorTime: AVAudioTIme

### `now()`

An AVAudioTime with a valid hostTime representing now.

``` swift
public static func now() -> AVAudioTime 
```

### `offset(seconds:)`

Returns an AVAudioTime offset by seconds.

``` swift
public func offset(seconds: Double) -> AVAudioTime 
```

### `timeIntervalSince(otherTime:)`

The time in seconds between receiver and otherTime.

``` swift
public func timeIntervalSince(otherTime: AVAudioTime) -> Double? 
```

### `toSeconds(hostTime:)`

Convert an AVAudioTime object to seconds with a hostTime reference

``` swift
public func toSeconds(hostTime time: UInt64) -> Double 
```

### `secondsToAudioTime(hostTime:time:)`

Convert seconds to AVAudioTime with a hostTime reference -- time must be \> 0

``` swift
open class func secondsToAudioTime(hostTime: UInt64, time: Double) -> AVAudioTime 
```
