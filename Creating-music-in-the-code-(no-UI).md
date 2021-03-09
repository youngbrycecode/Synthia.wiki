# How to write music (in the code)
### Initialize audio rendering interface
```
#include "AudioPlayer.h"
AudioPlayer audioPlayer;

if(audioPlayer.init(NULL) != AudioPlayerInitStatus::AUDIO_PLAYER_LOAD_SUCCESS) {
    //err
}
```
### Create song and load to buffer
```
AudioBuffer audioBuffer;
Song song(beatsPerMinute, timeSignatureTop, timeSignatureBottom);
//Create instrument derivation
Instrument* instrument = new InstrumentDerivation();
Part* part = song.addPart("partName", instrument);
```
### Add notes to the song
When you do this, keep track of the current location in the track in an integer.
```
int duration = 0;
duration = part->addQuarterNote(duration, note, octave, noteeffect1 | noteeffect2 | ...);
...
```
You can also add a baseline, but you should create another index for that. To add multiple notes at the same time, simply don't update your duration variable and continue to add new notes. While entering a song, it's important to always make sure that the duration of the baseline and the duration of the trebel line are the same. On top of that, you should also make sure they are on a measure boundary. To verify this, take the number for duration,
and divide it by 128. If the result is evenly divisible by the bottom number of your time signature, then you are on a measure boundary and good to go.
### Playing the song
```
//load song into audio buffer
audioBuffer.loadSong(song);

//load buffer into audio player
audioPlayer.playAudio(audioBuffer);
while(audioPlayer.isPlaying());
```

### Streaming a song
Coming soon~!

### Saving the song
```
song.saveAsWav("name"); //it will automatically add the .wav extension
```