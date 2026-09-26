# To crop a video

https://video.stackexchange.com/questions/4563/how-can-i-crop-a-video-with-ffmpeg

To crop a video with ffmpeg/ffcvt, Use the ffmpeg's [`crop` filter](https://ffmpeg.org/ffmpeg-filters.html#crop):

    ffmpeg -i in.mp4 -filter:v "crop=out_w:out_h:x:y" out.mp4

Where the options are as follows:

- `out_w` is the width of the output rectangle
- `out_h` is the height of the output rectangle
- `x` and `y` specify the top left corner of the output rectangle


## Original image

![original image][1]  
<sub>Original 320x240 image</sub>

## Example 1

![80x60][2]

To crop a 80&times;60 section, starting from position (200, 100):

    ffmpeg -i in.mp4 -filter:v "crop=80:60:200:100" -c:a copy out.mp4

* The audio is [stream copied][3] in this example, so re-encoding is avoided.

## Example 2

![bottom right quarter][4]

To crop the bottom right quarter:

    ffmpeg -i in.mp4 -filter:v "crop=in_w/2:in_h/2:in_w/2:in_h/2" -c:a copy out.mp4

This is the same as:

    ffmpeg -i in.mp4 -filter:v "crop=320/2:240/2:320/2:240/2" -c:a copy out.mp4

Which is the same as:

    ffmpeg -i in.mp4 -filter:v "crop=240:120:240:120" -c:a copy out.mp4

* You can refer to the input image size with `in_w` and `in_h` as shown in this first example. The output width and height can also be used with `out_w` and `out_h`.

## Example 3

![20 pixels from the top, and 20 from the bottom][5]

Crop 20 pixels from the top, and 20 from the bottom:

     ffmpeg -i in.mp4 -filter:v "crop=in_w:in_h-40" -c:a copy out.mp4

* The filter will automatically center the crop if `x` and `y` are omitted such as in this example.

## Previewing

You can take a crop (heh heh) and preview it live with `ffplay`:

    ffplay -i input -vf "crop=in_w:in_h-40"

This way you can experiment and adjust your cropping without the need to encode, view, repeat.

## Notes

* [`crop` filter documentation][6]

* Default encoder for MP4 is `libx264` (H.264 video) or `mpeg4` (MPEG-4 Part 2 video) depending on your `ffmpeg` build. See [FFmpeg Wiki: H.264 Video Encoding Guide][7] for more info.

* Instead of cropping and re-encoding, consider cropping upon playback. This is possible with any player worth using.

* Ancient `ffmpeg` builds used `-croptop`, `-cropbottom`, `-cropleft`, `-cropright` options instead of the `crop` filter. If this is the case for you then [get a modern `ffmpeg`][8]. Development is very active and there is no reason to use an antique.

# To scale a video

To scale up input video, from 960x544 to 1280x720.

960×544 是 1.7647，比 16:9（1.7778）"偏高"。放大到宽 1280 时高会变成 544 × (1280/960) = 725.333，多出来的那 5.333 px 其实等价于源端的 4 px（4 × 4/3 = 5.333）。而 960×540 正好是精确 16:9，再放大 4/3 倍就是精确的 1280×720：

`ffmpeg -i in.mp4 -vf "crop=960:540,scale=1280:720:flags=lanczos,setsar=1" -c:v libx264 -crf 18 -c:a copy out.mp4`

注：

- `crop=960:540` 不给 x/y 偏移时默认居中，即上下各裁 2 px（偶数偏移，4:2:0 下不会打乱色度相位）。
- `crop=w:h:x:y` 里的 y 是裁切窗口的起始行。想保住画面底部（比如有字幕）：crop=960:540:0:4（4 px 全从顶部裁）；想保住顶部：crop=960:540:0:0。(y=0 = 从最顶上开始取 540 行 = 丢掉底部 4 行)。
- 放大滤镜用 lanczos（上面的 bicubic 也可，lanczos 更锐一点）。
- 实测（ffmpeg 4.4.2，960×544 源）输出为 1280x720 [SAR 1:1 DAR 16:9]，比例零误差。

  [1]: http://i.stack.imgur.com/LAW6C.png
  [2]: http://i.stack.imgur.com/vqW5O.png
  [3]: http://ffmpeg.org/ffmpeg.html#Stream-copy
  [4]: http://i.stack.imgur.com/IwvRw.png
  [5]: http://i.stack.imgur.com/l1ILH.png
  [6]: http://ffmpeg.org/ffmpeg-filters.html#crop
  [7]: https://trac.ffmpeg.org/wiki/Encode/H.264
  [8]: http://ffmpeg.org/download.html