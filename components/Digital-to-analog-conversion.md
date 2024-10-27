# DAC (Digital to Analog Conversion)
This step is the beginning of the analog audio journey on the speaker.

This step is rather important because we can only add noise and lost precision on the audio, we won't be able to increase "quality".

## DAC Selection
Digital to Analog conversion is based around a PCM5252 from Texas Instrument DAC.
This one present some advantages for embedded boards like this project, compared to greater DAC in pure analog performance.

For example, it include internal PLL to generate audio clocks from a non audio related clock.
This is extremely usefull, since the raspberry pi isn't very precise on it's clocking circuit (jitter nor precision).
This replace the need for an external quartz nor PLL.

This chip also include a lot of digital options, like interpolation filters, DSP, and some other options like precise hardware volume.
This is usefull because it let us the raspberry processor free for other options, like board managements and any other tasks, more UI reserved !

