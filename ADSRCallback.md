# ADSRCallback

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Call back for values for attack, decay, sustain, and release parameters

``` swift
public typealias ADSRCallback = (AUValue, AUValue, AUValue, AUValue) -> Void
```

</dd>
</dl>
