<h1>Create a new instrument</h1>
<p>To define a new instrument, start by inheriting from the Instrument base class and override all pure virtual functions. </p>
<p>
getAttackDuration() and getReleaseDuration() should return floating point values for the number of seconds that must pass before the instrument reaches it's hold amplitude.
</p>
<p>
Function: sample(float time, float frequency, ...) should return a wave function based on that time and frequency. Basically, it should return the amplitude of the function at that time. The base class implements several helper functions to make this easier.
</p>
```float sample(float time, float freq, float noteTime, float noteDuration) {
    float voice = generateSinWave(time, freq);
    //voice += whatever else you want to add
    return voice;
}```
