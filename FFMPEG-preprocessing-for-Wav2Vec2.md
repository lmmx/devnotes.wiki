To convert an MP4 to WAV (resampled at 16kHz):

```sh
ffmpeg -i output.mp4 -ar 16000 -ac 2 -f wav output.wav
```

To split this into 5 minute chunks:

```sh
ffmpeg -i output.wav -f segment -segment_time 300 -c copy segmented/output%09d.wav
```

(Note the filenames will have 9 digits for the number here, probably excessive)

E.g.

```STDOUT
output000000000.wav
```
