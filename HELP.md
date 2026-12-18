## HearSonic

HearSonic captures short slices of incoming audio and plays them back as overlapping grains. You can slow them down, scatter them in time or feed them into a bank of tuned resonators. The harmonic wall was inspired by the Eargasm scene in RjDj.

In the standalone app, connect your headphones and press **Start listening**. Allow microphone access if prompted. In an AUv3 host, insert HearSonic as an effect on an instrument or audio track.

## Tilt and Warp

Drag the ball across the pad. Horizontal movement controls **Tilt** and vertical movement controls **Warp**.

- Move left towards **Dark** to slow the grains down. At the far left they play at half speed, an octave lower. The **Dark** strip sets the amount of bass boost on the wet signal.
- From the centre towards **Bright**, the grains stay at normal speed while harmonics and octave shimmer come in. The **Bright** strip sets the level of the harmonic wall across the whole pad.
- Move up for longer grains drawn from a wider span of the captured audio. At higher Warp settings, some grains play backwards. Turn up Resonance to hear frequency shifts and spectral feedback.

Use **Hold to bypass** to hear the dry input. Release the button to return to the mix. With VoiceOver, activate **Bypass** to switch between the two.

## Motion

Turn on **Motion** and tilt the device to roll the ball across the pad. You can still hold the ball in place with a finger or flick it across the pad. The Motion and Pin centre buttons appear on devices with an accelerometer and a gyroscope.

When the device lies flat, the ball returns to the centre of the pad. To set a different resting point, move the ball there and press **Pin centre**. To restore the original position, press and hold **Pin centre**, then choose **Reset centre**.

You can use the **Motion** slider in the Grain group even when the Motion button is off. It controls the movement of grains within the sound.

## Sound controls

Open a group and select a parameter to see its value, slider and description. Select it again to close the editor.

### Grain

Increase **Memory** to draw grains from further back in the input buffer and extend the effect tails. **Motion** controls how quickly the grains scan through that audio, how far they pan and how they pulse. At low **Grain response** settings, you can hear individual grains. Raise it for denser overlap and a stronger response to transients.

### Texture and Scale

To hear the chord clearly, put the ball near the centre and raise **Resonance** in Texture. Set the root with **Resonant pitch**, then choose a four-note chord in **Scale**. The harmonic wall uses the same chord. Lower **Damping** to filter out more high frequencies.

### Space

**Echo** sets the stereo delay level and feeds some of the repeats into **Space**. Raise Space for more reverb and octave shimmer. For longer tails, increase Memory in the Grain group.

### Input and output

**Input trim** affects both the dry signal and the effects. **Grit** breaks the sound into shorter fragments and adds saturation to the wet signal. **Dry / wet** blends the two paths before **Output gain**.

- **Environment** adapts the detection thresholds to the incoming sound and limits output peaks. This is the default in the standalone app.
- **Signal** responds to quieter sources and has no output limiter. This is the default in the AUv3 plug-in.

Bypass leaves the effects running, so you can switch back mid-decay. Input trim, Output gain and the Environment limiter still apply.

## Panic and Init

If you hear microphone feedback, press **Panic**. In the standalone app this stops audio, releases held MIDI notes and clears the effect buffers. Press **Start listening** to resume. In an AUv3 host, Panic clears the effect buffers and turns off Bypass.

**Init** resets the sound controls and Output gain. It keeps your Input mode, MIDI note assignment and saved sessions.

## Sample rate

In Settings, choose **Device rate (automatic)** to follow the audio device, or select 44.1, 48 or 96 kHz. Changing the sample rate restarts audio. In AUv3, the host sets the rate.

## Recording

The standalone app records the stereo output, including any changes you make as you play.

- **Record** starts a new take immediately.
- **History Machine** starts the take with audio from the buffer, then continues recording. For example, if the display reads **45 s ready**, your take starts 45 seconds before you pressed the button.

Press **Record** to stop either type of take, then choose where to save the file. If you started with **History Machine**, you can also press it again to stop.

### Buffer duration

Under **History Machine** in Settings, choose how much recent output to keep in memory. The default is 60 seconds. The other options are 15, 30, 120 and 300 seconds. A take that includes buffered audio can use up to twice the memory shown in Settings.

### Recording format

Under **Recording** in Settings, choose a format and check the estimated file size per minute.

- **AAC** (default) saves a 256 kbps M4A file, about 1.9 MB per minute. Above 48 kHz, HearSonic resamples the audio to 44.1 or 48 kHz before encoding.
- **FLAC** records lossless 24-bit audio at the processing rate. The estimate assumes a file size of 40–65% of uncompressed 24-bit PCM. The actual size depends on the audio.

Stop recording before changing the sample rate, buffer duration or file format.

## Sessions and presets

Select the session name to browse saved sessions and factory presets. The standalone app restores your last session when you reopen it. In AUv3, the host saves the session with the project.

To keep a particular sound, enter a name and choose **Save session**. To rename a session, load it, edit the name and choose **Update saved session**. To keep the original as well, choose **Save as new session**.

Saved sessions include Output gain, Input mode and the MIDI note assignment. Loading a factory preset leaves those three settings alone.

## MIDI

The standalone app listens to connected MIDI sources. In AUv3, route MIDI to HearSonic through the host. Open Settings and find **Notes control** in the **MIDI In** section.

### Pitch

- **Resonance pitch** (default) sets the chord root to the last note you played. Releasing the key leaves the pitch unchanged.
- **Grain playback pitch** transposes the grains relative to middle C (MIDI note 60). Middle C plays at the speed set by Tilt. An octave up doubles that speed.
- **Resonance + grain pitch** sets the chord root and transposes the grains together.

In both grain pitch modes, velocity and pressure affect grain level and response. Pitch bend changes playback speed and CC 74 moves the playback position through the captured audio. Grain playback also supports sustain and MPE.

### Gates

A held note opens the gate. If you hold several notes, the highest velocity sets the level. The sustain pedal holds the gate open. Echoes and reverb decay naturally after it closes.

- **Resonance pitch + gate** sets the chord root and gates the input to Resonance and the harmonic wall.
- **Echo gate** sends audio to Echo while you hold a note.
- **Space gate** does the same for reverb and shimmer.
- **Fragments gate** grabs the latest audio on each note and repeats short fragments while you hold the key.

## Effect chain

A rough sketch of processing flow; asterisk marks layers that also feed Echo and Space.

```text
+--------------------------+
| Mic / AU host input      |
| Input trim / cleanup     |
+--------------------------+
             |
             +------------------------------------------+
             |                                          |
             v                                          | Dry
+------------------------------------------+            |
| PARALLEL SOUND LAYERS                    |            |
| (* = also sent to Echo / Space)          |            |
|                                          |            |
| Filtered live input *                    |            |
| Tonal halo *                             |            |
| Capture -> Grains * ----------+          |            |
|                               |          |            |
| Live gesture --+--------------+          |            |
|                |              |          |            |
|                +--> Harmonics |          |            |
|                |        |     |          |            |
|                |        +-----+          |            |
|                |              v          |            |
|                |         Resonance * <-+ |            |
|                |             |         | |            |
|                |             +---------+ |            |
|                |                         |            |
|                +--> Shimmer <---+        |            |
|                        |        |        |            |
|                        +--------+        |            |
+------------------------------------------+            |
             |                                          |
             +-- * layers ---+                          |
             |               v                          |
             |      +--------------------------+        |
             |      | Echo  <---+              |        |
             |      |   |       |              |        |
             |      |   +-------+              |        |
             |      |   v                      |        |
             |      | Space <---+              |        |
             |      |   |       |              |        |
             |      |   +-------+              |        |
             |      +--------------------------+        |
             |                   |                      |
             v                   |                      |
+--------------------------+     |                      |
| Mix all effect layers    | <---+                      |
+--------------------------+                            |
             |                                          |
             +------------------+                       |
             |                  v                       |
             |      +--------------------------+        |
             |      | Harmonic wall <---+      |        |
             |      |     |             |      |        |
             |      |     +-------------+      |        |
             |      +--------------------------+        |
             |                  |                       |
             v                  |                       |
+--------------------------+    |                       |
| + Harmonic wall          | <--+                       |
| Low weight: bass boost   |                            |
| Grit: saturation         |                            |
+--------------------------+                            |
             |                                          |
             v                                          |
+--------------------------+                            |
| Dry / wet mix            | <--------------------------+
+--------------------------+
             |
             v
+--------------------------+
| Output gain / limiter    |
| Audio output             |
+--------------------------+
```
