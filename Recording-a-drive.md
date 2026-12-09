# Recording a drive

Every connection is one session and one log file. Everything the adapter says is in it, from the first setup command to the last reply.

## Before you set off

- **Do not clear codes first** if you are chasing a fault. Clearing erases the freeze frame, which records the conditions when the code set. The app saves the freeze frame at the start of every session.
- **Start on a cold engine** if warm-up matters to your problem (fuel trim, thermostat and coolant sensor faults usually do).
- The screen can go off and you can use other apps: on Android a notification shows that recording continues. **Keep the screen on while connected** is only for watching the live values.
- Decide whether you want **Record GPS position**. It adds where you drove to the log. See [[Privacy and safety]].

## While driving

- The **Live** tab shows gauges or a chart. Tap a gauge to add it to the chart.
- **Mark a moment** when something happens (a stumble, a noise). The mark is written into the log with its time and drawn as a flag on the charts. Do this only when it is safe; a passenger is better.

## Sample rate

An ELM327 adapter answers one request at a time, and most answer in 50 to 100 ms. If the app asks for 40 values in turn, each one comes round less than once a second. Two settings under **Settings → Signals to record** change that:

- **Several values per request** (on by default): asks for up to six fast values in one request. It works on CAN cars (nearly everything since 2008). If the car does not answer grouped requests the app notices and goes back to single ones.
- **Fast signals only**, or turning individual signals off: fewer values, each sampled more often. Slow-changing values such as coolant temperature and long-term fuel trim are polled less often than fast ones in any case.

## A drive that suits a fuel trim problem

1. Start recording on a cold engine.
2. Idle until fully warm, then two or three minutes more.
3. Drive ten minutes or more, with some steady cruising and a couple of firm accelerations.
4. Finish with a minute of warm idle, then stop and save.

Then see [[Analyzing a log]].
