# ViSoND maker

ViSoND maker is a web page that plays your data as sound, together with your video.
You drop your files on the page. The page draws all the data files on one time axis. It plays the data as notes or drum hits.

**Open the page:** https://nice-in-neuro.github.io/visond-maker/

Use Chrome or Firefox on a computer. We did not do tests in Safari or on a phone.

## Words on the page

- **Lane:** one data file on the page, with its settings and its sound.
- **Trace:** a signal over time, for example dF/F or speed.
- **Ethogram:** a list that gives the behavioral syllable of the animal in each video frame.
- **Event:** one moment in time, for example the start of a rear.
- **Loop:** the part of the recording that you select to play again and again, or to save.

## Prepare your files

All files must use the same time zero, in seconds. If one file starts late, you can correct it on the page with **Offset (s)**.

**Photometry, speed, or position.** Make a CSV file with two columns, time and value:

```
time_s,dFF
0.00,0.0132
0.05,0.0141
0.10,0.0127
```

- Calculate dF/F before you use the page. The page does not subtract the control channel.
- Remove all rows that contain NaN or empty cells. The page does not read a file that contains them.

**Events.** Make one CSV file for each type of event, with one start time on each line:

```
12.40
31.85
47.02
```

**Behavioral syllables (ethogram).** Make a file with one whole number for each video frame, one number on each line:

```
4
4
17
```

- Give a frame with no syllable the number -1, or NaN. Do not leave an empty line.
- The page uses the frame rate and the offset of the video. If your numbers have a different rate, type it in **Frames a second** on the lane.

**Video.** Use an MP4 file with H.264 video. The page cannot play AVI files.

**SLEAP and UMAP.** The page does not read these files directly.

- For SLEAP, write one coordinate or the speed to a CSV file with a time column. Then use it as a trace.
- For UMAP, write the start times of each cluster to its own CSV file. Then use each file as events.
- Do not drop a table of UMAP coordinates on the page.
- If a coordinate goes below zero, the page asks which column is the time. If all coordinates are above zero, the page can read one as the time and show no error.

## Make your first ViSoND

1. Open the page.
2. Drop your video in the **Video** box.
3. Drop your dF/F file in the box with the dashed line, below the lanes. The file becomes a **Trace as notes** lane.
4. Wait until the plot appears. A recording of one hour can take 10 seconds.
5. Drop your event files in the same box. Each file becomes a **Drum** lane.
   A file of behavioral syllables becomes an **Ethogram** lane.
6. Click **Play**.

The first time that you open the page, it downloads 47 MB. The first time that you click **Play**, it downloads its instrument sounds (148 MB). Wait for each download to end.

The page selects the type of lane from the numbers in the file. If the type is not correct, change the menu at the top of the lane. For example, a trace that has only whole numbers starts as **Spikes as notes**.

## What you hear

- **Trace:** a high value plays a high note, and a low value plays a low note. The page plays 20 notes for each second of the recording.
- **Events:** each event plays one drum hit.
- **Ethogram:** each change of syllable plays one drum hit. The drum is the same for all syllables. A strip shows each syllable in its own color.

The page smooths a trace by 0.1 seconds before it selects the notes. The line on the plot shows your values without this change.

A trace is silent when its value is in the lowest 5 percent. To hear these values also, clear the box **silent under the 5th percentile** on the lane.

## Look and listen

| To do this | Do this |
|---|---|
| Zoom in time | Turn the mouse wheel. On a trackpad, move two fingers up or down. |
| Move in time | Drag the plot. |
| See all of the recording | Click **Whole session**. |
| Start or stop the sound | Click **Play** or **Stop**, or push the space bar. |
| Change the speed | Use the **Speed** menu. The page starts at 1/5 of real time. |
| Change an instrument, a drum, or the scale | Click **Sound settings**. |
| See the video at one moment | Point at that moment on the plot. |
| Play one part again and again | Hold Shift and drag across the plot. Then click **Play**. |
| Remove the loop | Hold Shift and click the plot. |

## Save a video with sound

1. Hold Shift and drag across the plot to select a loop.
2. Set **Speed**. The saved video uses this speed.
3. Click **Save menu**.
4. Make sure that **ViSoND (video + sound)** is selected.
5. Click **Save**. The browser puts the file in your downloads folder.

A saved video can be 30 minutes long at most. At 1/5 of real time, a loop of 6 minutes makes a video of 30 minutes.

**CAUTION: Do not reload or close the page before you save. The page does not keep your files, lanes, or settings.**

## If there is a problem

| What you see | What to do |
|---|---|
| A red message that asks "Which column is the time?" | Type the number of the time column in **Time column**. The first column is 1. |
| A trace that starts as **Spikes as notes** | Change the menu at the top of the lane to **Trace as notes**. |
| A red message that says "is not a number" | Remove the text, NaN, and empty cells from the file. |
| "This browser cannot play" and the name of your video | Convert the video to MP4 with H.264. |
| A message about a MATLAB version 7.3 file | In MATLAB, save the variable again with `save('x.mat', 'x', '-v7')`. |
| The video and the data do not agree in time | Point at an event on the plot and look at the video. Then change **Offset (s)**. |
| A message that the numbers and the video frames do not agree | Make sure that the file has one number for each frame of this video. If it does not, type the correct rate in **Frames a second** on the lane. |
| The wrong column plays | Type the correct column numbers in **Time column** and **Value column**. |

## Other files that the page reads

The page also reads spike times from Kilosort, and `.npy` and `.mat` files. Click **What files can I drop?** on the page for the details.

## Your data stay on your computer

The page reads your files in the browser. It does not send them to a server.

## Credits

- The plot comes from [rasterViewer](https://github.com/SteinmetzLab/rasterViewer) of the Steinmetz lab. We changed it to play data.
- The drum sounds are the *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by Michael Fischer (Technopolis).
- The instrument sounds are FluidR3_GM by Frank Wen (MIT license).
- The page runs Python in the browser with [Pyodide](https://pyodide.org) (MPL-2.0).
- The page is part of [ViSoND](https://github.com/Smear-Lab/ViSoND).
