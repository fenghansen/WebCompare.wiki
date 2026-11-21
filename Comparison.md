[Guide home](https://github.com/fenghansen/WebCompare/wiki/English) · [简体中文](https://github.com/fenghansen/WebCompare/wiki/Comparison-zh)

## Look at the same part of every image

Select the six files from `examples/calibration` and open a 2×3 comparison. Zoom into the line pairs or gray patches. You can see how noise, blur and low light affect the same detail. Switch to the difference view, choose the first tile as the reference and use a gain of 2. Blur lights up the edges. Neutral patches stay black in the grayscale difference because the grayscale sample preserves their intensity.

![RGB difference from the first tile](https://raw.githubusercontent.com/fenghansen/WebCompare/main/examples/screenshots/difference.webp)

Save the current view as a PNG for a report, or use GIF to show a change. Frame-by-frame video comparison remains experimental and awaits hands-on acceptance by the author.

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
