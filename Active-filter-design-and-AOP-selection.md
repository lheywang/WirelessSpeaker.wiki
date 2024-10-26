# Audio signals filtering
In this page, let's dig a bit further on the analog design at the core of the speaker.
This design is responsible for splitting audio signals depending on their frequencies to be redirected to different amplifiers.
This is also known as the crossover filters.

## Architecture of the filters !
The architecture of filters on the board is complex, because we want the greatest signal linearity over frequency !

First, we have our reconstruction filter, which is followed by an high pass filter.
And, then we have our different filters per ways !

### Reconstruction filters
This filter is essential after a DAC IC, because the DAC only outputs some steps, at a fixed frequency (44.1 kHz, 48kHz... 384kHz).
We need to remove theses signals to get a clean smooth signal.

That's why we used a 5th order reconstruction filter, which cut a around 25 kHz. It's final attenuation is reached at 250 kHz with a -100 dB.

Some may ask the question why do we cut well after the minimal shannon frequency ? 
That's because we used interpolation on the DAC for theses sampling rates, to rejet the alliases of the signal well farther ! (Check signal spectrum for more informations !)

Thus, we don't need a particular brickwall filter here as we find in some cheap DAC chip (They don't use interpolation, so they're forced to cut a 16 kHz to reach a decent attenuation before the first alliases).

*WARNING : This theory is only working with interpolation. If we didn't use it, we effectively get alliases on the signal, and they're big with this filter since we didn't cut where it should.*

### High pass filter
An high pass filter is used, right after the reconstruction filter.
It's used to cut every frequencies below 7 Hz.

This filter is used to remove some excessive 1/f noise here. This noise, particularly present in frequencies below 10 Hz can induce some imprecisions on the sound.
This filter is also used to remove any DC offset. In this situation, a DC offset wouln't make that much arm to the audio signal.

### Crossover.

