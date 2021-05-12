# ThreadLockedAccessor

A property wrapper that ensures atomic access to a value, meaning thread-safe with implicit serial read/write access.
Multiple read accesses can potentially read at the same time, just not during a write.
By using `pthread` to do the locking, this safer then using a `DispatchQueue/barrier` as there isn't a chance of priority inversion.

``` swift
@propertyWrapper
public final class ThreadLockedAccessor<T> 
```

## Initializers

### `init(wrappedValue:)`

Initialize

``` swift
public init(wrappedValue value: T) 
```

## Properties

### `wrappedValue`

Wrapped value

``` swift
public var wrappedValue: T 
```

## Methods

### `mutate(_:)`

Provides a closure that will be called synchronously.
This closure will be passed in the current value and it is free to modify it.
Any modifications will be saved back to the original value.
No other reads/writes will be allowed between when the closure is called and it returns.

``` swift
public func mutate(_ closure: (inout T) -> Void) 
```
