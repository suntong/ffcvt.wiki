
## HEVC vs VP9

[HEVC, aka High Efficiency Video Codec, aka H.265](https://goo.gl/IZrDH2) can produce videos visually comparable to H.264's result, but in [about half the file size](https://trac.ffmpeg.org/wiki/Encode/H.265).

both HEVC and [VP9](https://developers.google.com/media/vp9/) provide about the same quality at a given stream size, yet HEVC has serious freeness issues: you are not allowed, without paying an extra fee, to have it as a part of any software that's preinstalled on a computer, use hardware-assisted implementations, and so on.

For thes reasons, support for VP9 is drastically more widespread than HEVC -- in browsers, https://caniuse.com/ says

- HEVC is 8% working 6% partial, while 
- VP9 is 75% working 4% partial.

Also, 

- HEVC usually goes with AAC, while
- VP9 with Opus; 

the list of client setups that support HEVC is nearly identical to the list of those that don't support Opus. And yeah, Opus is massively better than AAC.

So it would be a much better idea to use VP9 rather than HEVC in `ffcvt`. However, because [VP9](https://developers.google.com/media/vp9/) encoders took longer to mature than HEVC, so when `ffcvt` was initially developed, only HEVC was mature enough to be usable. Now is the time to use VP9 in `ffcvt` by default instead, because [as of today](https://developers.google.com/media/vp9/), 

> VP9 decoding is supported on over 2 billion end points including Chrome, Opera, Edge, Firefox and Android devices, as well as millions of smart TVs.

Alas, AV1 is not yet mature enough -- it beats both HEVC and VP9 by around
25% even in its early state.


## Official Sites

### VP9 Encoding Guide

**VP9 Encoding Guide**  
http://wiki.webmproject.org/ffmpeg/vp9-encoding-guide

## VP9 Video Encoding

**VP9 Video Encoding**  
https://developers.google.com/media/vp9/


## The CRF Encoding

### [Constant Rate Factor](https://gist.github.com/Vestride/278e13915894821e1d6f)

This method allows the encoder to attempt to achieve a certain output quality for the whole file when output file size is of less importance. This provides maximum compression efficiency with a single pass. Each frame gets the bitrate it needs to keep the requested quality level. The downside is that you can't tell it to get a specific filesize or not go over a specific size or bitrate.

### CRF Comparison

The following present the `crf` comparison data from above list in graph. Click on it to bring up the bigger and interactive graph.


