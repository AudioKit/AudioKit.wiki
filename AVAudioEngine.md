# Extensions on AVAudioEngine

## Methods

### `render(to:maximumFrameCount:duration:renderUntilSilent:silenceThreshold:prerender:progress:)`

Render output to an AVAudioFile for a duration.
\- Parameters
\- audioFile:​ A file initialized for writing
\- duration:​ Duration to render, in seconds
\- renderUntilSilent:​ After completing rendering to the passed in duration, wait for silence. Useful
for capturing effects tails.
\- silenceThreshold:​ Threshold value to check for silence. Default is 0.00005.
\- prerender:​ Closure called before rendering starts, used to start players, set initial parameters, etc.
\- progress:​ Closure called while rendering, use this to fetch render progress

``` swift
@available(iOS 11.0, macOS 10.13, tvOS 11.0, *)
    public func render(to audioFile: AVAudioFile,
                       maximumFrameCount: AVAudioFrameCount = 4_096,
                       duration: Double,
                       renderUntilSilent: Bool = false,
                       silenceThreshold: Float = 0.00005,
                       prerender: (() -> Void)? = nil,
                       progress progressHandler: ((Double) -> Void)? = nil) throws 
```
