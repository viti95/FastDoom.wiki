 PCM Music format is unsigned 8-bit PCM, and supports 11025, 22050 or 
 44100 Hz frequencies. 
 
 Use SOX to convert files to RAW format, for example:
```bash
 sox D_E1M1.ogg -r 44100 -e unsigned -b 8 -c 1 MUS_1.RAW
```

 Folders used for music are these:
 * Doom:     \MUSIC\DOOM1\MUS_*.RAW
 * Doom2:    \MUSIC\DOOM2\MUS_*.RAW
 * TNT:      \MUSIC\TNT\MUS_*.RAW
 * Plutonia: \MUSIC\PLUTONIA\MUS_*.RAW