_(NB, edited from https://askubuntu.com/a/214351/843820)_

# Softsubs

For all formats that support streaming text format subtitles:

Basic example using default [stream selection][1] behavior while [stream copying][2] the audio:

    ffmpeg -i input.mkv -c copy -c:s copy output.mp4

Example to stream copy **all** of the video and audio streams, convert the all text based subtitle input streams (SRT, ASS, VTT, etc) to the streaming text format, and set the language for the first two subtitle streams.

    ffmpeg -i input.mkv -map 0 -c copy -c:s copy -metadata:s:s:0 language=eng -metadata:s:s:1 language=ipk output.mp4

Same as above but re-encode the video and audio to formats compatible with the MP4 container (H.264 video:

    ffmpeg -i input.mkv -map 0 -c:v libx264 -c:a aac -c:s mov_text -metadata:s:s:0 language=eng -metadata:s:s:1 language=ipk output.mp4

Same as above but use the [`-map`][3] option to choose the first video stream, second audio stream, and third subtitle stream:

    ffmpeg -i input.mkv -map 0:v:0 -map 0:a:1 -map 0:s:2 -c:v libx264 -c:a aac -c:s mov_text -metadata:s:s:0 language=eng output.mp4

Ref:

* [How to use the `-map` option to choose streams][7]

# Hardsubs

### Text based subtitle format inputs

Use the [subtitles filter][4] to "burn-in" text based subtitle formats (SRT, ASS, VTT, etc). Note that this requires re-encoding, so it will by much slower than using softsubs.

See [FFmpeg Wiki: Subtitles][6]

  [1]: https://ffmpeg.org/ffmpeg.html#Stream-selection
  [2]: https://ffmpeg.org/ffmpeg.html#Stream-copy
  [3]: https://ffmpeg.org/ffmpeg.html#Advanced-options
  [4]: https://ffmpeg.org/ffmpeg-filters.html#subtitles
  [5]: https://ffmpeg.org/ffmpeg-filters.html#overlay
  [6]: https://trac.ffmpeg.org/wiki/HowToBurnSubtitlesIntoVideo
  [7]: https://stackoverflow.com/a/12943003/1109017

# Other subtitle related references

- [Extract Subtitles](https://trac.ffmpeg.org/wiki/ExtractSubtitles)
- [FFMPEG An Intermediate Guide/subtitle options](https://en.wikibooks.org/wiki/FFMPEG_An_Intermediate_Guide/subtitle_options)

