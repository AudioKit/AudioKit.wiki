# FormatConverter.BitDepthRule

An option to block upsampling to a higher bit depth than the source.
For example, converting to 24bit from 16 doesn't have much benefit

``` swift
public enum BitDepthRule 
```

## Enumeration Cases

### `lessThanOrEqual`

For example:​ don't allow upsampling to 24bit if the src is 16

``` swift
case lessThanOrEqual
```

### `any`

allow any conversaion

``` swift
case any
```
