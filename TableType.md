# TableType

Supported default table types

``` swift
public enum TableType 
```

## Enumeration Cases

### `sine`

Standard sine waveform

``` swift
case sine
```

### `triangle`

Standard triangle waveform

``` swift
case triangle
```

### `square`

Standard square waveform

``` swift
case square
```

### `sawtooth`

Standard sawtooth waveform

``` swift
case sawtooth
```

### `reverseSawtooth`

Reversed sawtooth waveform

``` swift
case reverseSawtooth
```

### `positiveSine`

Sine wave from 0-1

``` swift
case positiveSine
```

### `positiveTriangle`

Triangle waveform from 0-1

``` swift
case positiveTriangle
```

### `positiveSquare`

Square waveform from 0-1

``` swift
case positiveSquare
```

### `positiveSawtooth`

Sawtooth waveform from 0-1

``` swift
case positiveSawtooth
```

### `positiveReverseSawtooth`

Reversed sawtooth waveform from 0-1

``` swift
case positiveReverseSawtooth
```

### `harmonic`

Sine root + harmonics, with harmonic amplitudes as percentages of root amplitude

``` swift
case harmonic([Float])
```

### `zero`

Zeros

``` swift
case zero
```

### `custom`

Custom waveform

``` swift
case custom
```
