# loadAudioSignal(audioURL:)

Load the audio information from a url to an audio file
Returns the floating point array of values, sample rate, and frame count

``` swift
public func loadAudioSignal(audioURL: URL) -> (signal: [Float], rate: Double, frameCount: Int)? 
```

## Parameters

  - audioURL: Url to audio file
