# Charts and the route map

<img src="https://raw.githubusercontent.com/drlholloway/hangar18/main/docs/screenshots/chart_extras.png" width="300">

## Lanes

The chart is a stack of lanes on one time axis. Each signal is scaled to its own range, so an engine speed and a fuel trim can be read together. The top and bottom of a signal's range are printed at the lane's edge. Touch the chart (or hover with a mouse) to read every value at that moment.

**Signals** opens the picker. Tick up to six. Use the **layers button** next to a ticked signal to draw it in another signal's lane; each keeps its own scale, the first on the left edge and the second on the right. This is for seeing how one follows the other, for example short-term fuel trim against purge.

## State strip

The fuel system's state (open loop, closed loop) runs along the top as a colored strip; closed loop is always green. Text values from [[Manufacturer data]] get a strip too.

## Marks

Marks you made while driving are dashed red lines with their text.

## Live chart

The live chart scrolls as samples arrive. Choose how much history it shows (30 seconds to 10 minutes).

## Session chart

In a saved session:

- **Pinch** to zoom, and **slide two fingers** to move along. On a Mac, pinch on the trackpad.
- Or drag the ends of the slider under the chart.
- **Whole session** goes back to the full length.

## Route

If GPS was recorded, the session view has a **Route** card: the shape of the drive, north up, with an open circle at the start, a filled one at the end and a scale bar. **Color by** picks the signal: blue is the low end of its range and red the high end.

No map is downloaded. The app makes no network calls, so there are no streets, only the line you drove.
