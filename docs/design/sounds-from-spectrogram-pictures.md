# Sounds from pictures of spectrograms

For a sound people know well (an animal, a bird, a shutter), a patch tuned by adjectives rarely convinces. A published picture of
the real sound's spectrogram gives numbers to aim at, with no recording used.

1. **Pick the picture.** One clean voice, short, at most 10 to 20 ms a pixel column (about 6 ms for small birds). Use only recordings
   marked CC0 as references, and note page, author and date. A CC0 mark on a recording of someone's branded sound does not free that sound.
2. **Know its scales.** The frequency axis is often logarithmic and its top moves with the file's sample rate. Colour is level: map
   each pixel along the picture's own colour path.
3. **Read it column by column.** The pitch line, the level of each harmonic, the noise between them, how fast it starts and ends.
4. **Rebuild it.** One partial per harmonic, all on the same gliding pitch line, plus shaped noise. A large animal needs 15 to 30
   harmonics; three or four sound like a toy.
5. **Clicks and strokes.** Read the waveform picture for the timing; the spectrogram is too coarse in time and only gives colour.
6. **Compare.** Draw the result's spectrogram beside the reference at the same scale and correct the largest difference first.
7. **Let a person listen.** The agent cannot hear: it reports measurements, never quality. Offer takes that differ by design; once one
   is picked, improve only that one, and give sliders for matters of degree.

Traps: background birds and hum read as harmonics (limit the band); pitch that steps between notes where a voice glides.
