# Audio signals filtering
In this page, let's dig a bit further on the analog design at the core of the speaker.
This design is responsible for splitting audio signals depending on their frequencies to be redirected to different amplifiers.
This is also known as the crossover filters.

## Global architecture
The audio filter architecture look like this : 
![Filters](.data/Filters%20architecture.png)

On this picture, we can see differents blocks :
- First, there are the inputs, which are right after the DAC. Theses are differential outputs. The chain will remain differential all along the chain, up to the amplifiers.
- Second, there is "three" blocks per channel
    - One low pass 7th order Bessel filter
    - One high pass 7th order Bessel filter
    - One wire
- Then, we find some analog math operations (addition and substraction)
- And to finish, some preamplifier before the power amplifiers

Now, let's explore a bit more all of theses blocks !
## Detailled architecture
### Filters
For the most newbie, you probably don't know what's a bessel filter. Here a link that explain it in details [link](https://en.wikipedia.org/wiki/Bessel_filter).
You just need to know that this type of filter offer a linear group delay, thus it won't add a lof of distorsion in the passèband region. 
They're order are quite high, this is the counterpart of the this type of filter.

### Analog maths
And here is the real core. Two basic operations : Plus and Minus. 
But ... why ? 

We use this technique to split audio signals, and report the passband signals as a negative effect on the other band. This greatly improve analog performance !

Just imagine : If we used a lot of filter to remove unwanted signals for each output (there is now 8 of them !). And what happen if one doesn't perfectly match the spec (because of tolerance on a component for example), we then create a hole, where none of the speaker fetch this frequency, or two of them. This add a lot of inconsistencies in the frequency response !

Another case : Theses filters are chained by one, but what happens for the medium where two filters are needed ? This filter is then slower than the other, and we get a weird behavior here...

That's why we used math on the signals.
By doing ALl - Bass - Trebbles, we create our medium channel, without any delay more than propagation time in the IC and the PCB. This delay is actually near 0 in audio range.
And now, what happen if a filter drift a bit ? Well, the coefficient for the substraction drift a bit, and a frequencies that was played on the trebbles may be played on the medium. If speaker are correctly choosed, this isn't an issue at all ! 
And until we manage to keep tolerances tight enough to not drift too much, we don't need extremely precise resistors and capacitors !

And for the bass, we're just doing the sum of both bass channels divided by two, to create a center bass channel.

### Pre-amplifiers
Theses preamplifiers are only here to provide an analog way to boost of attenuate a channel, to create for example a basic equializer. Nonetheless, they're design utility is more to compensate some analog variations rather than creating an EQ, which can be more easily and precily inside of the DAC, on the DSP Core.

## Selecting components
Now, let's talk about a black magic of the design : The component selections.

### Design parameters
First, we need to get some parameters, dependant from the design : 
- Maximal gain : Here, we use a factor of 5. That's more than enough (A gain of 2 without attenuation is already enough to hit the supply rails).
- Maximal frequency :Here, we use 22.05 kHz. (That's 44.1 kHz /2, to match the Shannon critera [link](https://en.wikipedia.org/wiki/Shannon_Criteria) of the slowest audio range. In any case, we can't hear much higher)
- Maximal output voltage : The DAC is supplied with a 3.3V supply, and output ~2VRMS signals. Let's consider 3V Peak signals (6V P-P).
- DAC Resolution : 24 bits 'even if advertised as 32b, it's impossible to do an 32b DAC actually

### Computed requirements for the AOP
- Gain Bandwith (Fmax * Gain) --> 110 000 which is 110 kHz. We'll use 220 kHz to ensure security (and because 110 kHz GBW AOPs cost near nothing, so we can afford them !)
- Maximal slew rate (sine only : 2 *  PI * Fmax * Output amplitude). Then divide by 1 000 0000 to get the value in V/us. And you end with with ~0.4V / us, which is... nothing ! Let's consider 1V of slew rate here.
- And noise floor. We divide 6V (Peak to Peak) by 2^24. We get ~350 nV for the smallest bit possible.We actually don't want an error of more than 0.5 LSB, thus 178 nV. That a pretty easy to achieve value !
- Vos : Offset voltage between IN+ and IN-. Here we don't care, we handle AC signals.
- Low frequency noise : It exists, and few uV between 0.1 - 10 Hz. We need to test, and if it's not that great in this range, we add a small high pass value !