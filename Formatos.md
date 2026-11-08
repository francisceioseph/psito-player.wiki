# Formatos

| Formato | Extensões | Tags | Duração | Testado com arquivo real |
|---|---|---|---|---|
| FLAC | `.flac` | Sim | Sim | Sim |
| MP3 | `.mp3` | Sim | Sim | Sim |
| Ogg Vorbis | `.ogg` | Sim | Sim | Sim |
| Opus | `.opus` | Sim | Sim | Sim |
| M4A | `.m4a` | Sim | Sim | Sim |
| WAV | `.wav` | Em parte: sem ano nem faixa | Sim | Sim |
| WMA | `.wma` | Sim | Sim | Sim |
| WavPack | `.wv` | Sim (APEv2) | Sim | Sim |
| AIFF | `.aiff`, `.aif` | Sim | Sim | Sim |
| AAC | `.aac` | Só ID3v2, se o arquivo tiver | Contada pelos quadros | Sim |
| Monkey's Audio | `.ape` | Sim (APEv2) | Sim | **Ainda não:** só o cabeçalho foi testado |

Um álbum num arquivo só, com um `.cue` de mesmo nome ao lado (ou a tag `CUESHEET` no FLAC), aparece com as faixas separadas. Só vale um arquivo por cue sheet.

Um arquivo com tags ilegíveis toca mesmo assim, com o nome do arquivo como título.

Arquivos e pastas com ponto no começo do nome ficam de fora, para a lixeira de um disco não entrar na biblioteca.
