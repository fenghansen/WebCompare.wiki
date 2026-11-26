[Guide home](https://github.com/fenghansen/WebCompare/wiki/English) · [简体中文](https://github.com/fenghansen/WebCompare/wiki/Comparison-zh)

## Look at the same part of every image

Select the six files from `examples/calibration` and open a 2×3 comparison. Zoom into the line pairs or gray patches. You can see how noise, blur and low light affect the same detail. Switch to the difference view, choose the first tile as the reference and use a gain of 2. Blur lights up the edges. Neutral patches stay black in the grayscale difference because the grayscale sample preserves their intensity.

![RGB difference from the first tile](https://raw.githubusercontent.com/fenghansen/WebCompare/main/examples/screenshots/difference.webp)

Save the current view as a PNG for a report, or use GIF to show a change.

## Compare four videos

In the Personal workbench, switch to **Video mode**, open `examples/video`, and select the four MP4 files in filename order. Open a **2 × 2** comparison. The sample places a subject from VideoMatte240K in a simple room with a window and floor. The four tiles show the composited `RGB` clip, the alpha matte `α`, `RGB × α`, and `RGB × (1 − α)`. Each clip has 15 frames and runs for one second. [Source and processing details](https://github.com/fenghansen/WebCompare/blob/main/examples/video/README.md)

Press **Play** to view all four clips in sync. Pause to enter a frame number, step through frames or use the progress slider. Double-click a tile to step through that clip independently. Zoom, pixel inspection and difference views work on the current frame.

![The Personal video workbench showing four matting clips](https://raw.githubusercontent.com/fenghansen/WebCompare/main/examples/screenshots/video.png)

Personal uses available resources for images and video, including source-resolution media. Use a browser with WebCodecs over HTTPS or a loopback address. On a local NVIDIA system, the **Decoder** menu can enable NVDEC. Clips that fail to decode there fall back to the browser.

Choose **Frame controls → Linked** to step all tiles while retaining their offsets. **Reset frame alignment** clears the offsets and returns to frame 1. When playing zoomed out, the workbench can use previews and restore full-resolution frames on pause.

## Prepare a comparison from a script

The Python CLI can control an installed desktop workbench. Inside a Windows portable folder, run `.\webcompare-ctl.cmd`; inside a Linux portable folder, use `./webcompare-ctl`.

```sh
webcompare-ctl compare results/reference results/method_a
webcompare-ctl template-schema --output schema.json
webcompare-ctl template-example --output comparison.json
```

Fill in your paths, groups and layout in `comparison.json`, then run `webcompare-ctl create-template comparison.json`. The command returns an ID. Use `webcompare-ctl open ID` to return to that comparison.

On a headless server, start a Personal service and generate a link using the same account and state directory:

```sh
webcompare-ctl compare --target web --no-open results/reference results/method_a
```

Open the returned URL in a browser on the computer running the SSH tunnel.

To follow a comparison through the code, open the flow guide from the workbench. Each step connects picking, decoding or displaying an image to its source file.
