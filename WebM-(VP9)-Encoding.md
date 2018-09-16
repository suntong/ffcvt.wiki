
## HEVC vs VP9

[HEVC, aka High Efficiency Video Codec, aka H.265](https://goo.gl/IZrDH2) can produce videos visually comparable to H.264's result, but in [about half the file size](https://trac.ffmpeg.org/wiki/Encode/H.265).

both HEVC and [VP9](https://developers.google.com/media/vp9/) provide about the same quality at a given stream size, yet HEVC has serious freeness issues: you are not allowed to have it as a part of any software that's preinstalled on a computer, use hardware-assisted implementations, and so on, without paying an extra fee.

For this reason, support for VP9 is drastically more widespread than HEVC -- no idea about standalone use, but in browsers, https://caniuse.com/ says

- HEVC is 8% working 6% partial, while 
- VP9 is 75% working 4% partial.

Also, 

- HEVC usually goes with AAC, while
- VP9 with Opus; 

the list of client setups that support HEVC is nearly identical to the list of those that don't support Opus. And yeah, Opus is massively better than AAC.

So it would be a much better idea to use VP9 rather than HEVC in `ffcvt`. However, because [VP9](https://developers.google.com/media/vp9/) encoders took longer to mature than HEVC, so when `ffcvt` was initially developed, only HEVC was mature enough to be usable. Now is the time to use VP9 in `ffcvt` by default instead.

Alas, AV1 is not yet mature enough -- it beats both HEVC and VP9 by around
25% even in its early state.


## Official Sites

### VP9 Encoding Guide

**VP9 Encoding Guide**  
http://wiki.webmproject.org/ffmpeg/vp9-encoding-guide

## VP9 Video Encoding

**VP9 Video Encoding**  
https://developers.google.com/media/vp9/


