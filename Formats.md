# Formats

| Format | Extensions | Tags | Duration | Tested with a real file |
|---|---|---|---|---|
| FLAC | `.flac` | Yes | Yes | Yes |
| MP3 | `.mp3` | Yes | Yes | Yes |
| Ogg Vorbis | `.ogg` | Yes | Yes | Yes |
| Opus | `.opus` | Yes | Yes | Yes |
| M4A | `.m4a` | Yes | Yes | Yes |
| WAV | `.wav` | Partly: no year or track number | Yes | Yes |
| WMA | `.wma` | Yes | Yes | Yes |
| WavPack | `.wv` | Yes (APEv2) | Yes | Yes |
| AIFF | `.aiff`, `.aif` | Yes | Yes | Yes |
| AAC | `.aac` | Only ID3v2, if the file has it | Counted from the frames | Yes |
| Monkey's Audio | `.ape` | Yes (APEv2) | Yes | **Not yet:** only the header was tested |

An album in a single file, with a `.cue` of the same name next to it (or a `CUESHEET` tag in a FLAC), shows up as separate tracks. Only one file per cue sheet is supported.

A file whose tags cannot be read still plays, with its file name as the title.

Files and folders whose names start with a dot are left out, so a drive's trash does not enter the library.
