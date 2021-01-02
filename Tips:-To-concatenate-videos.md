(Shortened url: https://fars.ee/Jhvf)

- To concatenate 2-part videos into one, without re-encoding:

  `ffmpeg -safe 0 -f concat -i <(find . -type f -name '*.mp4' -printf "file '$PWD/%p'\n" | sort) -c copy output.mkv`

- To concatenate 2-part videos into one, with encoding:

  `ffmpeg -i 01.mp4 -i 02.mp4 -filter_complex "[0:v] [0:a] [1:v] [1:a] concat=n=2:v=1:a=1 [v] [a]" -map "[v]" -map "[a]" -c:v libvpx-vp9 -b:v 0 -crf 43.8 -c:a libopus -b:a 64k -c:s copy out.mkv`

See [here](https://stackoverflow.com/questions/7333232/) for more explanations and discussions.

- To concatenate 2-part videos into one, with encoding, using `ffcvt` (version `v1.6+`):

```
export FFCVT_O=' -i 02.mp4 -filter_complex [0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a] -map [v] -map [a] -speed 2'
nice ffcvt -nc -debug 1 -f 01.mp4
```
