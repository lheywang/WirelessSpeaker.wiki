# Audio signals filtering
In this page, let's dig a bit further on the analog design at the core of the speaker.
This design is responsible for splitting audio signals depending on their frequencies to be redirected to different amplifiers.
This is also known as the crossover filters.

## Architecture of the filters !
The architecture of filters on the board is complex, because we want the greatest signal linearity over frequency !

![Filters](../.data/Filters.png)

The first thing we can see is the big number of filters !
In fact, they're design to ensure the greatest audio response, not only to their work approximately...

### Reconstruction filters
This filter is essential after a DAC IC, because the DAC only outputs some steps, at a fixed frequency (44.1 kHz, 48kHz... 384kHz).
We need to remove theses signals to get a clean smooth signal.

That's why we used a 5th order reconstruction filter, which cut a around 25 kHz. It's final attenuation is reached at 250 kHz with a -100 dB.

Some may ask the question why do we cut well after the minimal shannon frequency ? (22.05 kHz)
That's because we used interpolation on the DAC for theses sampling rates, to rejet the alliases of the signal well farther (every kFs, thus here to ~352 kHz)! (Check signal spectrum for more informations !)

Thus, we don't need a particular brickwall filter here as we find in some cheap DAC chip (They don't use interpolation, so they're forced to cut a 16 kHz to reach a decent attenuation before the first alliases, near 23 kHz).

*WARNING : This theory is only working with interpolation. If we didn't use it, we effectively get alliases on the signal, and they're big with this filter since we didn't cut where it should.*

### High pass filter
An high pass filter is used, right after the reconstruction filter.
It's used to cut every frequencies below 7 Hz.

This filter is used to remove some excessive 1/f noise here. This noise, particularly present in frequencies below 10 Hz can induce some imprecisions on the sound.
This filter is also used to remove any DC offset. In this situation, a DC offset wouln't make that much arm to the audio signal.

### Crossovers points
The overall crossover architecture has been designed using an extensive simulation on both QSPICE or LTSpice.

This lead to precise value, and the near garanty to match our expectations !

All of the filters are using an odd order number, for a specific reason. I've added a pole a bit after the main cutoff frequency, to increase the rolloff, without affecting more than necessary to cutting rollof. This also enable the use of a final AOP where we can influe on the overall gain, if any attenuation was done on the previous sections. This ensure a consistent filtering between all stages !

The bass crossover use a third order crossover, where the trebbles use a 5th order crossover. This is done to leave a bit more bass to the wideband speaker on the side, and thus let a bit of directivity on the audio signal (the bass aren't perfectly centered).
At the opposite, the trebbles and the mediums are mounted on the same axis, thus it's not necessary, and more than that, even not really recommendable to leave a too big crossover region. That's why there is 5th order filters !

### Crossover architecture
To ensure a consistency in the phase of the signals, the same architecture has been used for all filters. 
This architecture is respectfully an MFB (Multi FeedBack) active filters. This lead to the greatest precision in the output response; It also enable a more precise control on the Q and Gain of the overall filter.

**NOTE** : *In this situation, both of the Sallen-Key and MFB architecture would probably gave the same results since we're working at audio ranges. 

You will find more informations on theses two excellent applications notes from Analog Devices : 
![SallenKey](https://www.analog.com/media/en/training-seminars/tutorials/mt-222.pdf)
![MFB](https://www.analog.com/media/en/training-seminars/tutorials/mt-220.pdf)

We packed all of theses filters onto a single block on the PCB.

### Differential behavior
But some will ask : If the DAC output differential signals, and the amplifier accept both single ended and differential signals, what are you doing on the filters ? 

And yes, all of the filters are differentials. While fully differential AOP exists, they remain way too expensive compared to the number used on this schematic. While they offer mostly superior performance, they also cost between 10 to 100 times the cost of a great classic AOP.

That's why we used a lot of RC4558 AOP, with their classic SOIC8 footprint (thus, they can be swapped for another reference at your conveniences, this will work since footprints are the same).

All of theses packages includes 2 amplifiers, which are used for both "side" of the differential signal. Thus, we're getting a fake differential amplifier, where transistor are matched by construction (AOP are near on the silicum, and de facto not that different, which is more than enough on our case).
In every case, we provide a fine gain boot per channel on the differents side of the signals to compensate for any small variations.

All of the filters are based on this IC and some precision components (< 1% resistor and < 2% NP0/C0G capacitors). This ensure a consistency between every devices.
In any cases, extremes cases where handled in the design to ensure a more than convenable performance for all units.



