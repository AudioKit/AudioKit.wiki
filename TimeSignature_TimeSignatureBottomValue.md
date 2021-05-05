# TimeSignature.TimeSignatureBottomValue

Denominator of the time signature

``` swift
public enum TimeSignatureBottomValue: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `two`

According to MIDI spec, second byte is log base 2 of time signature 'denominator'

``` swift
case two = 1
```

### `four`

According to MIDI spec, second byte is log base 2 of time signature 'denominator'

``` swift
case four = 2
```

### `eight`

According to MIDI spec, second byte is log base 2 of time signature 'denominator'

``` swift
case eight = 3
```

### `sixteen`

According to MIDI spec, second byte is log base 2 of time signature 'denominator'

``` swift
case sixteen = 4
```
