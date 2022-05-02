# MIDITimeout

A class that performs an action block, then starts a timer that
catches timeout conditions where a response is not received.
Since the external caller is responsible for what constitutes success,
they are expected to call succeed() which will prevent timeout from
happening.

``` swift
@objc open class MIDITimeout: NSObject 
```

## Inheritance

`NSObject`

## Nested Type Aliases

### `ActionClosureType`

Void to void block

``` swift
public typealias ActionClosureType = () -> Void
```

## Initializers

### `init(timeoutInterval:onMainThread:success:timeout:)`

Initialize timeout

``` swift
public init(timeoutInterval time: TimeInterval,
                onMainThread: Bool = true,
                success: @escaping ActionClosureType,
                timeout: @escaping ActionClosureType) 
```

#### Parameters

  - time: Time Interval
  - onMainThread: Whether to perform on main thread
  - success: Closure to run on success
  - timeout: Closure to run on timeout

## Methods

### `perform(_:)`

Perform timeout

``` swift
public func perform(_ block: () -> Void) 
```

#### Parameters

  - block: Closure to call

### `succeed()`

Shorter name for calling success on main thread

``` swift
public func succeed() 
```
