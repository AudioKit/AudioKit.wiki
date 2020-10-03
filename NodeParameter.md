# NodeParameter

NodeParameter wraps AUParameter in a user-friendly interface and adds some AudioKit-specific functionality.
New version for use with Parameter property wrapper.

``` swift
public class NodeParameter
```

## Properties

### `parameter`

AU Parameter that this wraps

``` swift
var parameter: AUParameter!
```

### `value`

Value of the parameter

``` swift
var value: AUValue
```

### `boolValue`

Boolean values for parameters

``` swift
var boolValue: Bool
```

### `minValue`

Minimum value

``` swift
var minValue: AUValue
```

### `maxValue`

Maximum value

``` swift
var maxValue: AUValue
```

### `range`

Value range

``` swift
var range: ClosedRange<AUValue>
```

## Methods

### `automate(events:startTime:)`

Begin automation of the parameter.

``` swift
public func automate(events: [AutomationEvent], startTime: AVAudioTime? = nil)
```

If `startTime` is nil, the automation will be scheduled as soon as possible.

#### Parameters

  - events: automation curve
  - startTime: optional time to start automation

### `ramp(to:duration:)`

Automate to a new value using a ramp.

``` swift
public func ramp(to value: AUValue, duration: Float)
```

### `stopAutomation()`

Stop automation

``` swift
public func stopAutomation()
```

### `recordAutomation(callback:)`

Records automation for this parameter.

``` swift
public func recordAutomation(callback: @escaping (AUParameterAutomationEvent) -> Void)
```

#### Parameters

  - callback: Called on the main queue for each parameter event.

### `stopRecording()`

Stop calling the function passed to `recordAutomation`

``` swift
public func stopRecording()
```

### `associate(with:identifier:)`

This function should be called from Node subclasses as soon as a valid AU is obtained

``` swift
public func associate(with avAudioUnit: AVAudioUnit, identifier: String)
```

### `associate(with:index:)`

Helper function to attach the parameter to the appropriate tree

``` swift
public func associate(with avAudioUnit: AVAudioUnit, index: Int)
```

#### Parameters

  - avAudioUnit: AVAudioUnit to associate with
  - index: Position of the parameter

### `beginTouch(value:)`

Sends a .touch event to the parameter automation observer, beginning automation recording if
enabled in ParameterAutomation.
A value may be passed as the initial automation value. The current value is used if none is passed.

``` swift
public func beginTouch(value: AUValue? = nil)
```

#### Parameters

  - value: Initial value

### `endTouch(value:)`

Sends a .release event to the parameter observation observer, ending any automation recording.
A value may be passed as the final automation value. The current value is used if none is passed.

``` swift
public func endTouch(value: AUValue? = nil)
```

#### Parameters

  - value: Final value
