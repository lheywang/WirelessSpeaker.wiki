# Audio signals filtering
In this page, let's dig a bit further on the analog design at the core of the speaker.
This design is responsible for splitting audio signals depending on their frequencies to be redirected to different amplifiers.
This is also known as the crossover filters.

## Architecture of the filters !
The architecture of filters on the board is complex, because we want the greatest signal linearity over frequency !

[[Filters.png]]

The first thing we can see is the big number of filters !
In fact, they're design to ensure the greatest audio response, not only to their work approximately...

### Reconstruction filters
This filter is essential after a DAC IC, because the DAC only outputs some steps, at a fixed frequency (44.1 kHz, 48kHz... 384kHz).
We need to remove theses signals to get a clean smooth signal.

That's why we used a 5th order reconstruction filter, which cut a around 25 kHz. It's final attenuation is reached at 250 kHz with a -100 dB.

Some may ask the question why do we cut well after the minimal shannon frequency ? (22.05 kHz)
That's because we used interpolation on the DAC for theses sampling rates, to rejet the alliases of the signal well farther (every kFs, thus here to ~352 kHz)! (Check signal spectrum for more informations !)

Thus, we don't need a particular brickwall filter here as we find in some cheap DAC chip (They don't use interpolation, so they're forced to cut a 16 kHz to reach a decent attenuation before the first alliases, near 23 kHz).

*WARNING : This theory is only working with interpolation. If we didn't use it, we effectively get alliases on the signal, and they're going to be big with this filter since we didn't cut where it should.*

### High pass filter
An high pass filter is used, right after the reconstruction filter.
It's used to cut every frequencies below 7 Hz.

This filter is used to remove some excessive 1/f noise here. This noise, particularly present in frequencies below 10 Hz can induce some imprecisions on the sound.
This filter is also used to remove any DC offset. In this situation, a DC offset wouln't make that much arm to the audio signal.
Another usage is to cut the frequencies where the audio response start to degrade a lot.

### Crossovers points
The overall crossover architecture has been designed using an extensive simulation on both QSPICE or LTSpice.

This lead to precise value, and the near garanty to match our expectations !

All of the filters are using an odd order number, for a specific reason. I've added a pole a bit after the main cutoff frequency, to increase the rolloff, without affecting more than necessary to cutting rollof. This also enable the use of a final AOP where we can influe on the overall gain, if any attenuation was done on the previous sections. This ensure a consistent filtering between all stages !

The bass crossover use a third order crossover, where the trebbles use a 5th order crossover. This is done to leave a bit more bass to the wideband speaker on the side, and thus let a bit of directivity on the audio signal (the bass aren't always perfectly centered).
At the opposite, the trebbles and the mediums are mounted on the same axis, thus it's not necessary, and more than that, even not really recommendable to leave a too big crossover region. That's why there is 5th order filters !

### Crossover architecture
To ensure a consistency in the phase of the signals, the same architecture has been used for all filters. 
This architecture is respectfully an MFB (Multi FeedBack) active filters. This lead to the greatest precision in the output response; It also enable a more precise control on the Q and Gain of the overall filter.

**NOTE** : *In this situation, both of the Sallen-Key and MFB architecture would probably gave the same results since we're working at audio ranges. 

You will find more informations on theses two excellent applications notes from Analog Devices : 
[SallenKey](https://www.analog.com/media/en/training-seminars/tutorials/mt-222.pdf)
[MFB](https://www.analog.com/media/en/training-seminars/tutorials/mt-220.pdf)

We packed all of theses filters onto a single block on the PCB.

*WARNING : Theses documents are valuable ressources for designing the crossover system, but as a reminder : simulations and tries will always be more important.*
*Thus we used them as bases, rather and absolute truth* 

### Differential behavior
But some will ask : If the DAC output differential signals, and the amplifier accept both single ended and differential signals, what are you doing on the filters ? 

And yes, all of the filters are differentials. While fully differential AOP exists, they remain way too expensive compared to the number used on this schematic. While they offer mostly superior performance, they also cost between 10 to 100 times the cost of a great classic AOP.

That's why we used a lot of RC4558 AOP, with their classic SOIC8 footprint (thus, they can be swapped for another reference at your conveniences, this will work since footprints are the same).

All of theses packages includes 2 amplifiers, which are used for both "side" of the differential signal. Thus, we're getting a fake differential amplifier, where transistor are matched by construction (AOP are near on the silicum, and de facto not that different, which is more than enough on our case).
In every case, we provide a fine gain boot per channel on the differents side of the signals to compensate for any small variations.

All of the filters are based on this IC and some precision components (< 1% resistor and < 2% NP0/C0G capacitors). This ensure a consistency between every devices.
In any cases, extremes cases where handled in the design to ensure a more than convenable performance for all units.

## Which points are required to ensure the greatest audio quality ?
The human ear is a pretty fantastic organ, capable of earing most precise sounds, as well as loud sounds.
This is great for us, but on the electronic point of view, this don't let us some imprecisions somewhere, or the audio will be degraded.

So, which points are important to check ?

There is two different parameters :
- Amplitude
- Phase

But since the ear isn't a measurement tool, the phase isn't really important by it's own. The ear doesn't have the reference to compare.
I'm not saying the phase is not important, in fact, this is crucial, but on another form.

This form is the group delay. 

The group delay is the latency for a frequency to go trough the system. And that's a point where the ear is well trained, to ear latencies between noises (basically to know the direction of the sound).
And, the group delay is simply dPhi / dF, and that's where the phase is important.

QSPICE produced theses graphs : 
[[Plots.png]]

There is three parts :
- The group delay
- The cumulated response
- The individual responses

Every graphs where plotted for 1% resistors (1% less, perfect match, 1% more) and 10%, 5% capacitor, on the same principle.

Whats we can see is some excellents results : 
- The delay group is near constant, at a very small delay (the lower end of frequencies is 10Hz, where we don't really care). According some data [Wikipedia : Audio Group Delay](https://en.wikipedia.org/wiki/Group_delay_and_phase_delay#Group_delay_in_audio)
    - Less than 3.2 ms at 500 Hz is inaudible, perfect, we have 500 us !
    - Less than 2 ms at 1 lkHz. We have 400 us.
    - Less than 1 ms at 2 kHz. We have 300 us.
    - Less than 1.5 ms at 4 kHz. We have 300 us.
    - Less than 2 ms at 8 kHz. We have 300us.
    - And, in fact, the audible range of 3.2 ms in the lowest ranges is got at 100 Hz, in the worst case.
- The constant amplitude response of the signal is seen on the second graph.
    - An aubible break on the spectrum may be arround 1.5 dB for a well trained ear. We are more constrained to something like +- 800mdB on the full range, this won't affect that much the signal. A very well trained ear could potentially ear the drop when switching from the bass to the mediums, but after this is inaudible. The switch from the mediums to the high only induce a + 100mdB spike, which is nothing. And on the far end, the gain is beyond the median human ear, as well as small enough to not be audible for not specialists.
- The last graph showh the individual responses for the three channels.
    - There isn't a lot of data to extract here, it's more shown as references.

As we seen, the filters design is pretty neat here, where we're reaching an high precision design without a lot of expensives components. For reference, this whole audio part is costing arround 20€ without channel amplifiers, which add by their own 30€ !

And that's all of the active filter design for the speaker !


