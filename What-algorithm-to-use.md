# Rising Edge
The most basic trigger method that OVGen supports.

Good for any really basic waveforms (Square, Saw, ect.)

Wave can be complicated as long as only the lowest frequency rises from the "Zero Line"

Ex. NES Chiptune (No DPCM)

# Peak Speed
Default. Slow but stable for all waveforms, especially high-pass filtered.

Calculates the lowest frequency in the spectrum every cross and triggers at its minimum cross length.

This is all around good trigger. If you don't know which
trigger to use, use this one.

Ex. FM Synthesizer
# Max Length *
Sum up the length every cross, and pick the biggest value.

Faster alternative to Peak Speed.

Good if a wave is complicated and not filtered.

Ex. Low Pass Filtered Saw

# Max Rectified Area *
Sum up the absolute amplification value every cross, and pick the biggest value.

Good for "sync" waves, Amplitude Modulation, and Ring Modulation  

Ex. Complicated C64 Chiptune

# No Trigger
If a wave perfectly matches the frame rate, it's the 
best "trigger" out of all of them.

Ex. A finely tuned Modular Synth

# Trigger level
Set this to a non-zero value for any wave that has a DC offset.

The **Auto** setting calculates the mean of the minimum and maximum amplitude every cross, and uses that as the level.

# External Trigger
[Read this if you don't know what an external trigger is.](https://electronics.stackexchange.com/questions/240251/how-does-external-trigger-work-in-an-oscilloscope)

Works exactly how a physical oscilloscope would function, as if the input were to be a WAV file. Best trigger out of all.

Ex. Anything that doesn't flanger or have polyphony

# Scan phase
For trigger algorithms marked with "*", you can choose positive, negative, or both scan phases.

The other trigger algorithms above rely on rising up from negative to positive phase.

**XY mode** doesn't rely on triggers at all.