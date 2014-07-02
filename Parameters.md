Parameters are arguments to Operations.  They come in three varieties for audio rate, control rate, and constant values. When something is declared as an AKParameter, it is at audio rate.  AKControl and AKConstant should be used for slower rate variables. 

AKAudio is a parameter usually designated as an audible signal.  AKStereoAudio is a left and right pair of AKAudio signals.  

An AKArray is used for an arbitrarily long array of AKParameters.