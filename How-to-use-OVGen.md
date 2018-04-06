This page covers how to use OVGen.

***

# Downloading

The downloads are located in the [Releases](https://github.com/Zeinok/OVGen/releases) tab of the OVGen repository.  
Download `OVGen-x64.zip` and extract the zip file and run `OVGen.exe`

***

# Interface

When you open up OVGen, it greets you with an interface. The rendering area is on the left, and the options and WAV files are on the right.

***

# Rendering section

There are some options for customizing the visuals, which are:

## No file writing (preview only)
Used to test your settings of the entire project. When you're finished testing, disable this option.
## Smooth Line
Uses anti-aliasing to make the waveforms less sharp.
## Background Color
Changes the background color of the entire video.
## Framerate
How many frames are output within one second of the project. 60 is for NTSC rate and 50 is for PAL rate. If you have a 100Hz monitor for instance, use 100 to make full advantage.
## Columns
The number of columns each channel will be separated into.
## Line Width
How thick the waveform lines are, in pixels.
## CRT Style
The waveforms appear blurry as if they were represented on a CRT oscilloscope.
## Grid
The grid is a set of lines making a rectangular space for each channel. You can also change its line thickness and color, or to not render it.
## Middle Line
The middle lines are horizontal lines that appear across the zero-amplitudes of all channels. Has the same line thickness, color, and disabling features as the Grid.
## Canvas Size
The output resolution of the project in "(Width)x(Height)" pixels.
## Flow Direction
The way multi-channel visualizations are oriented on the screen.
## Show Output
This option is not listed in the Rendering options and is instead located at the upper-right corner of the preview plane. Check this option if you want to see the projects' rendering in real time. Uncheck if you're worried of your systems' performance. Enabling the option is important for previewing your settings.

***

# Files section

This includes an option to output the video to MP4 format with [FFMPEG](https://ffmpeg.zeranoe.com/builds/) (separate download) + command line and master audio specification (otherwise export each frame as a PNG image), and a manager for the visualizer's own WAV files. Since OVGen is x64-only at the moment, the 64-bit Windows version of FFMPEG is strongly recommended.

The file manager includes the options to add WAV files, remove WAV files, swap channels, and configure channels. Channels can be configured by the **gear** icon, or by double-clicking a WAV file. You can also configure all channels at once using **Set All**.

One neat trick is that you can select multiple WAV files in a row on the file explorer and import them all at once in one click.

You can have 256 channels at the maximum, but make sure all WAV files you loaded are in the same sample rate.

***

# Channel configuration

These options are per-channel-specific.

## Channel Label
Channel label can help name the channel if a viewer doesn't understand what is going on.
## Set Wave Color
Changes the color of the channel itself.
## Pulse width modulated color
Modifies the color of the channel on the fly, depending of what duty cycle it's playing. This ignores **Set Wave Color**.
## Algorithm
The algorithm to use, depending on wave complexity. Refer to [What algorithm to use](https://github.com/Zeinok/OVGen/wiki/What-algorithm-to-use) for more information.
## Scan Phase
This option is only for Max Length and Max Rectified Area algorithm, you can configure them to scan positive part or/and negative part.
## Horizontal time
The scale of the waveform view, in milliseconds.
## Trigger level
If you don't use **Auto Trigger** or **Peak Speed**, then this option is useful for offset waves.
## External Trigger
You can load an audio file and use it as trigger source, make sure it have same sample rate and synced with the WAV file to scope.
## Amplify
Makes the amplitude of the channel higher. The synonym of normalization.  
Value can be decimal and negative.
## Auto Amplify
The button besides amplify text box called [Auto], clicking this to make OVGen find the biggest amplify value
## Max Scan Time
You can define the limit of an algorithm here, it's multiplied with horizontal time. 
## Audio channel
You can either mix all channels in the WAV file to scope, or solo a single channel. A WAV with up to 256 channels may work.

***

# Exporting

Save the output to a location on your computer. Disable **No file writing** and click **Start**.