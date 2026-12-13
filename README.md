# Espresso extraction simulator

An interactive simulator for dialing in espresso. Adjust temperature, time, dose, yield in the cup, grind and roast, and the point for your shot moves on the extraction chart (TDS versus extraction yield). Ratio and caffeine are calculated automatically.

Runs entirely in the browser, with nothing to install: https://twice30.github.io/espresso-simulator/

## Features

- Sliders for temperature, total time, dose, yield in the cup, grind, roast and bean type, with green bands marking the optimal range (the temperature band follows the roast)
- Extraction chart with an adjustable target zone and a taste estimate (acidity, sweetness, bitterness, body)
- Uneven extraction toggle that shows what crooked tamping or channeling does to the shot
- Settings dialog (gear icon, top right) to change slider limits, steps and the target zone for your own machine and grinder
- Your last values and settings are remembered in the browser
- Short explanations of TDS and EY, how to read the chart, and a list of common problems
- Optional anonymous visitor statistics (this month and all time), without cookies, via GoatCounter
- English and Romanian, switchable with the flags in the top right corner

## How to use it

Make a shot, note the parameters, enter them in the simulator to see what to expect, then compare with the taste. Change one thing at a time.

## Visitor statistics

The page can show how many people visited this month and in total. It uses [GoatCounter](https://www.goatcounter.com), which is free for non-commercial use and sets no cookies.

1. Create a GoatCounter site and note its code, for example `espresso` for `https://espresso.goatcounter.com`.
2. In the GoatCounter site settings, enable "Allow adding visitor counts on your website".
3. Set `GC_CODE` near the top of the script in `index.html` to your code and push.

While `GC_CODE` is empty, nothing is loaded and the statistics section stays hidden.

## Notes

The model is simplified and the values are approximate. The trends are realistic, the exact numbers depend on your beans, machine and grinder. The grind scale is generic: 1 is the finest, higher is coarser, so set the range to match your grinder.

## Run locally

Open `index.html` in a browser. It loads Chart.js from a CDN, so it needs an internet connection.
