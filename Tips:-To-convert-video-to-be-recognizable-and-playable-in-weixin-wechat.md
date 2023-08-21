# ffcvt now able to convert video to be recognizable and playable in weixin/wechat

I found that the `.mp4` file downloaded from youtube cannot be recognizable and playable in weixin/wechat.  
But _**now**_, that is history, with the [introduction of the `-t wx` option as the convertion type](https://github.com/suntong/ffcvt#release-v170).

**UPDATE:**

With [Release v1.12.0](https://github.com/suntong/ffcvt#release-v1120), it is now able to have specific CRF environment variable for `libx26?` types, which is what the `wx` type bases on. I.E., to override the default CRF setting, use:

`export FFCVT_CRF4=33.8`

Or whatever you like (the greater the value is, the less video quality retained, thus the less space the result file will take).

### How to use

Download it [here](https://github.com/suntong/ffcvt/releases/), make sure it is [`v1.7.0`](https://github.com/suntong/ffcvt/releases/tag/v1.7.0) or newer.

- If you don't have a Linux system to use `ffcvt`, here is how to installed the `ffmpeg` it needs under Windows, in just 15 _easy_ steps, taken from [wikihow](https://www.wikihow.com/Install-FFmpeg-on-Windows), provided that you know how to figure out the rest of the missing dots, as all the documents here are written for Linux/MacOS.
  * Else install [WSL](https://community.chocolatey.org/packages/wsl) and free yourself from the bondage of Microsoft, and embrace an open world.
  * There is WSL and there is WSL 2. If you don't know the exact differences between them, then I suggest to install the original WSL. That's what I did, and
  * All the recent demos are run from within my Debian WSL -- If you don't know whether to choose Debian or Ubuntu, then I suggest to choose Debian.
- Also, refer to other howtos in this wiki for how to use `ffcvt`, e.g., [YouTube encoding](https://github.com/suntong/ffcvt/wiki/Example:-YouTube-Encoding) by using the `-t youtube` option as the convertion type.

Real-life example:

```
export FFCVT_O='-speed 2 -af volume=3.2'

$ nice ffcvt -nc -t wx -f LaunchATrashCanWithLiquidNitrogen.mkv

== Transcoding: LaunchATrashCanWithLiquidNitrogen.mkv
] ffmpeg -i LaunchATrashCanWithLiquidNitrogen.mkv -speed 2 -af volume=3.2 -c:v libx264 -x264-params crf=33 -c:a aac -b:a 48k -q:a 3 LaunchATrashCanWithLiquidNitrogen_.m4v

Done.
Org Size: 37666 KB
New Size: 15121 KB
Saved:    59% with 22545 KB
Time: 40.7739939s at 2021-09-09 18:14:33


Transcoding completed in 40.7749958s
Org Size: 36 MB
New Size: 14 MB
Saved:    59%
```

As we can see from the following screenshot,

![image](https://user-images.githubusercontent.com/422244/132874060-650eda80-4cff-4f3f-a54e-f10adb527b5b.png)

Videos over **5 minutes** can be sent (the 05:08pm one, the one having the conversion log as shown above, from the source [here](https://www.youtube.com/watch?v=t9Kch6UdBw4)), and another one, the 06:06pm one (source is [here](https://www.youtube.com/watch?v=3K-63xjFiSE)), the length is almost **20 minutes**! 

However, it turns out that, the above 18:51 video of 22.43M in size is luckiest maximum that I got, as you can see that a shorter but slightly bigger video file was failed to be sent, let alone the previous longer and bigger files (the failed second last was: 0:18:10, 25.4M, 25410735). 

![image](https://user-images.githubusercontent.com/422244/132921956-8ddb89ae-97ce-4891-ada1-b6f05fe763c5.png)


Ref:

- https://superuser.com/questions/684955/converting-audio-to-aac-using-ffmpeg
- https://superuser.com/questions/322354/using-ffmpeg-to-encode-a-raw-video-to-h-264-format

# How to Install FFmpeg on Windows

**Written by** [Jack Lloyd](https://www.wikihow.com/Author/Jack-Lloyd)  
[Last Updated: May 23, 2021](https://www.wikihow.com/Install-FFmpeg-on-Windows#)

FFmpeg is an open-source media tool you can use to convert any video format into the one you need. The tool is command-line only, which means it doesn't have a graphical, clickable interface. If you're used to installing regular graphical Windows programs, installing FFmpeg may seem complicated at first—but don't worry, it's actually pretty easy! This wikiHow teaches you the simplest way to install FFmpeg on your Windows PC.

## Steps

1. [](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-1-Version-6.jpg)

[![Image titled Install FFmpeg on Windows Step 1](https://www.wikihow.com/images/thumb/9/95/Install-FFmpeg-on-Windows-Step-1-Version-6.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-1-Version-6.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-1-Version-6.jpg)

**Go to [**https://ffmpeg.org/download.html**](https://ffmpeg.org/download.html).** This brings you to a page containing the latest FFmpeg install packages and binary files.
  * If you don't have an app that can decompress files ending with the .7z file extension, such as [WinRAR](https://www.wikihow.com/Use-WinRAR) or [7Zip](https://www.wikihow.com/Open-7z-Files), **you must** install one before you can continue.

------

2. [![Image titled Install FFmpeg on Windows Step 2](https://www.wikihow.com/images/thumb/2/20/Install-FFmpeg-on-Windows-Step-2-Version-5.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-2-Version-5.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-2-Version-5.jpg)

**Click the Windows logo.** It's the blue square with a white window inside.

[](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

[![](data:image/svg+xml;base64,PHN2ZyBpZD0iTGF5ZXJfMSIgZGF0YS1uYW1lPSJMYXllciAxIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyMDAgMjAwIj48ZGVmcz48c3R5bGU+LmNscy0ye2ZpbGw6I2ZmZn08L3N0eWxlPjwvZGVmcz48cGF0aCBkPSJNMTAwIDIuNTZBOTcuNDQgOTcuNDQgMCAxIDEgMi41NiAxMDAgOTcuNDQgOTcuNDQgMCAwIDEgMTAwIDIuNTYiIG9wYWNpdHk9Ii41Ii8+PHBhdGggY2xhc3M9ImNscy0yIiBkPSJNMTAwIDIwMEExMDAgMTAwIDAgMCAxIDYxLjA3IDcuODZhMTAwIDEwMCAwIDAgMSA3Ny44NSAxODQuMjhBOTkuMzggOTkuMzggMCAwIDEgMTAwIDIwMHptMC0xOTQuODdhOTQuOSA5NC45IDAgMCAwLTM2LjkzIDE4Mi4yOSA5NC45IDk0LjkgMCAwIDAgNzMuODYtMTc0Ljg0QTk0LjI3IDk0LjI3IDAgMCAwIDEwMCA1LjEzeiIvPjxwYXRoIGNsYXNzPSJjbHMtMiIgZD0iTTg1IDYwLjM5Yy0zLjEzLTEuNDctNi44OS0xLjk0LTYuODkgMi44N3Y3My4yMWMwIDQuNDcgMy40MSA1LjEgNi45MiAzbDQ5LjYtMzUuN2MzLjc0LTIuNzYgMi41My01LjUyLS4zMS03Ljg4eiIvPjwvc3ZnPg==)](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

[](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

[](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

[](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

[](https://eb2.3lift.com/pass?tl_clickthrough=true&redir=https%3A%2F%2Fbs.serving-sys.com%2FServing%2FadServer.bs%3Fcn%3Disi%26pl%3DVAST%26optOut%3D0%26iv%3D2%26interactionsStr%3D1084350624%257E%257E0%257E%257E%257E%255EClick.Linear.2084875211%257E0%257E2084875211%257E11100%26pos%3D6595%26ebRandom%3D6189758741660210325%26dg%3D1076290440%26ta%3D-1%26usercookie%3Du2%3D4b6b2e60-8ba6-489d-a1b8-b5f945c89cfa%26gdpr_consent%3D%26gdpr%3D0%26sessionid%3D5830597376189482779%26rtu%3D%24%24https%3A%2F%2Fad.doubleclick.net%2Fddm%2Ftrackclk%2FN1246643.3325855MIQ%2FB26262309.309604188%3Bdc_trk_aid%3D502469146%3Bdc_trk_cid%3D154998971%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bltd%3D%24%24&bc=5.555&pr=2.495&brid=9015&bmid=3658&clid=8049555&biid=3658&aid=33008782293221845820&did=31942&tid=8447826&bcud=5555&sid=22070&ts=1631159646&cb=51604)

------

3. [![Image titled Install FFmpeg on Windows Step 3](https://www.wikihow.com/images/thumb/f/fd/Install-FFmpeg-on-Windows-Step-3-Version-6.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-3-Version-6.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-3-Version-6.jpg)

**Click **Windows builds from gyan.dev**.** This takes you to a page that contains FFmpeg builds specifically for Windows that contains all of the hardware libraries you could possibly need.
  * If you prefer, you could click **Windows builds by BtbN** instead, which is another Windows build of FFmpeg. There are a variety of builds available from different websites---the official FFmpeg website may add more as they become available.

------

4. [![Image titled Install FFmpeg on Windows Step 4](https://www.wikihow.com/images/thumb/b/b5/Install-FFmpeg-on-Windows-Step-4-Version-6.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-4-Version-6.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-4-Version-6.jpg)


**Scroll down to the "git" section.** It's about halfway down the page between the set of green boxes and the "release" sections.

------

5. [![Image titled Install FFmpeg on Windows Step 5](https://www.wikihow.com/images/thumb/3/3f/Install-FFmpeg-on-Windows-Step-5-Version-5.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-5-Version-5.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-5-Version-5.jpg)

**Click the link to download **ffmpeg-git-full.7z**.** The full text of the link is [https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z). This link downloads the latest FFmpeg files to your PC in a compressed format.

------

6. [![Image titled Install FFmpeg on Windows Step 6](https://www.wikihow.com/images/thumb/9/92/Install-FFmpeg-on-Windows-Step-6-Version-6.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-6-Version-6.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-6-Version-6.jpg)

**Extract the downloaded file.** Here's how:
  * Right-click the Windows/Start button and select **File Explorer**.
  * Click the **Downloads** folder in the left panel (you may have to click **This PC** first to find it).
  * Right-click **ffmpeg-\*-git-\*full\_build.7z** (the file name will vary depending on the current release).
  * Select **Extract Here** and wait for the files to extract. This creates a new folder with the same name as the .7z file.

------

7. [![Image titled Install FFmpeg on Windows Step 7](https://www.wikihow.com/images/thumb/b/b9/Install-FFmpeg-on-Windows-Step-7-Version-6.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-7-Version-6.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-7-Version-6.jpg)

**Rename the extracted folder to FFmpeg.** To do this, just right-click the folder, type FFmpeg, and press the **Enter** key.

------

8. [![Image titled Install FFmpeg on Windows Step 8](https://www.wikihow.com/images/thumb/f/ff/Install-FFmpeg-on-Windows-Step-8-Version-5.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-8-Version-5.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-8-Version-5.jpg)

**Click the FFmpeg folder once and press **Control+X**.** This "cuts" the folder from the Downloads folder so you can paste it into the root of your hard drive.

------

9. [![Image titled Install FFmpeg on Windows Step 9](https://www.wikihow.com/images/thumb/d/d1/Install-FFmpeg-on-Windows-Step-9-Version-5.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-9-Version-5.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-9-Version-5.jpg)

**Click **This PC** in File Explorer.** It's the computer icon in the left panel.

------

10. [![Image titled Install FFmpeg on Windows Step 10](https://www.wikihow.com/images/thumb/9/97/Install-FFmpeg-on-Windows-Step-10-Version-3.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-10-Version-3.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-10-Version-3.jpg)

**Double-click your hard drive.** It's usually called "Windows (C:)" or "Local Disk (C:)" but the name and drive letter may vary.

------

11. [![Image titled Install FFmpeg on Windows Step 11](https://www.wikihow.com/images/thumb/2/27/Install-FFmpeg-on-Windows-Step-11-Version-2.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-11-Version-2.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-11-Version-2.jpg)

**Right-click a blank area of the right panel and select **Paste**.** This moves the folder to the root of your hard drive.

------

12. [![Image titled Install FFmpeg on Windows Step 12](https://www.wikihow.com/images/thumb/0/0e/Install-FFmpeg-on-Windows-Step-12-Version-4.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-12-Version-4.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-12-Version-4.jpg)

**Open the system environment variables control panel.** Here's how:
  * Press **Windows key** + **S** to open the search bar.
  * Type system variables into the search bar.
  * Click **Edit the system environment variables** in the search results.
  * Click the **Environment variables** button in the bottom-right area of the window.

------

13. [![Image titled Install FFmpeg on Windows Step 13](https://www.wikihow.com/images/thumb/4/4f/Install-FFmpeg-on-Windows-Step-13-Version-4.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-13-Version-4.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-13-Version-4.jpg)

**Select the Path variable under "User variables for (your name)" and click **Edit**.** A list of paths will appear.

------

14. [![Image titled Install FFmpeg on Windows Step 14](https://www.wikihow.com/images/thumb/e/ea/Install-FFmpeg-on-Windows-Step-14-Version-3.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-14-Version-3.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-14-Version-3.jpg)

**Add the FFmpeg binary directory to the path.** This will allow you to easily run FFmpeg commands at the command prompt without having to type out the full path to FFmpeg. Here's how:
  * Click the **New** button to open a new blank line below the bottom-most path.
  * Type C:\\ffmpeg\\bin. Or, if you placed the FFmpeg folder on a different drive or in a different folder, replace this path with that location instead (remember to leave \\bin at the end).
  * Click **OK**. Now you'll see the FFmpeg path and the end of the "Path" variable in the upper portion of the window.

------

15. [![Image titled Install FFmpeg on Windows Step 15](https://www.wikihow.com/images/thumb/f/f5/Install-FFmpeg-on-Windows-Step-15-Version-3.jpg/aid2167531-v4-728px-Install-FFmpeg-on-Windows-Step-15-Version-3.jpg.webp)](https://www.wikihow.com/Install-FFmpeg-on-Windows#/Image:Install-FFmpeg-on-Windows-Step-15-Version-3.jpg)

**Click **OK** to save your changes.** You've now installed FFmpeg and set the proper environment variables. To confirm that FFmpeg is working, open the command prompt and run this command to see the version number: 

`ffmpeg -version`