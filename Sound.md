# Sound

Audio is played by [mpv](https://mpv.io/).

## Under Settings, Playback

- **Play without gaps between tracks** joins songs made to play together. On by default.
- **Crossfade** overlaps the end of a song and the start of the next, for 3 to 12 seconds. Songs in a row from the same album stay seamless, so gapless still works where it matters. Off by default.
- **Fade when pausing** lowers and brings back the sound gradually when you pause and resume. Off by default.
- **ReplayGain** levels the volume with the values in the tags. **Track** levels each song, and **Album** keeps the differences within an album. The player does not calculate these values: tag your files first with a tool like `rsgain`.
- **Keep the computer awake while playing** keeps the screen on and prevents automatic suspend. Off by default.
- **Notify when the track changes** shows a system notification. Off by default.

## Equalizer

Under **Settings, Equalizer**, turn on the switch and choose a preset or move the ten bands, from 31 Hz to 16 kHz, between -12 and +12 dB. The change applies while the song plays.

Presets: Flat, Rock, Pop, Jazz, Classical, Electronic, More bass, More treble and Vocals. Moving a band makes it **Custom**.

With the switch off, the presets and the bands are disabled, and your choice stays visible.

The overall volume drops a little when a band goes up, so the sound does not distort.
