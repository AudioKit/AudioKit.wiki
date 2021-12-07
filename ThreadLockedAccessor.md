# ThreadLockedAccessor

A property wrapper that ensures atomic access to a value, meaning thread-safe with implicit serial read/write access.

``` swift
@propertyWrapper
public final class ThreadLockedAccessor<T> 
```

Multiple read accesses can potentially read at the same time, just not during a write.

By using `pthread` to do the locking, this safer than using a `DispatchQueue/barrier` as there isn't a chance of priority inversion.

By using `_modify { }` instead of `set { }` for mutation, direct and exclusive mutability is provided. In cases where get-then-set semantics may otherwise exist on wrapped value types (such as with subscript setters on `Array` or `Dictionary`), these remain stable during concurrent access by assuring the get and set happen in a single operation, and also provides a performance improvement.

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
