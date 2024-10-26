# Amplifiers !
How do we amplify the output of the DAC, which is arround 3V RMS to a signal that is strong enough for a speaker ? 

## Choosing the right amplifier
To select the ideal amplifier, we need to define multiple criteria, such as : 
- Wanted quality
- Distorsion
- Output power
- Minimal Impedance

but there is some more parameters, such as : 
- Power source
- Cooling

In our case, the two last are the most restrictives !

## Class-A / AB amplifiers
Theses two types, based on transistor in linear mode are the best ones respectfully to the first parameters.

But theses ones has a enormous drawback : They heat. A lot. And they draw a lot of power, due to their very poor efficiency (around 40%). 
That's a very bad point on a restraint enclosure where we can't put a 3 kg copper bloc to evacuate the heat.

And, another drawback : They need a symetrical supply, and they can't be stopped.
This is another bad point, since we only get a single +20V supply.
Generating negatives rails is possible, but difficult to make, and even worse if we need clean ones !
This kind of circuit also need some cooling, another expense !

That's why we didn't choose them, because they were too difficult to integrate.
I actually recommended them for a standalone amplifier where you can get, trough a transformer a simple symetrical supply !
And you're also getting cooling !

## Class D
Theses one are the horror for audiophiles !

Theses ones, based on a four quadrant chopper. Since theses transistor are used in ohmic region, we can use them as controlled switchs. Since theses transistor are big enough to show a closed resistance into the mOhm region, they only heat a few percents of the transmitted power.

That's why a lot of portable systems as well as high power systems use them.

And, since they're operating on the a four quadrant mode, they only need a single supply ! They will in fact "emulate" a symetrical supply to the speaker by connecting first, one side to the supply and the opposite to the ground, and then reverse theses connections.

But they have a major drawback : They induce switching frequencies and horrors like this on the audio signal.
That's why a particular attention shall be ported to the filtering on the ouput of theses amplifiers to remove any high frequencies switching noise.

Theses amplifiers are known to induce an high distorsion (> 10%) when used a full power range.
When kept behind it's value, the amplifier will only show a small distorion (< 0.1%) 

## Used solution
In our speaker, to ensure the best quality as possible, we choose to use three class-D amplifiers, which are running at a fraction of their maximal power (7/8W for a 30W channel, on a 60W amplifier).

This naturally increase part price and PCB size, but this is the best option to keep a low distorsion over the full audio range, while maintaining the greatest efficiency !

All of theses speakers are configured to produce the lowest gain as possible (20 dB), which is ~10. 
Thus, we can use high quality AOP to produce the cleanest signals. And, theses AOP are logically showing a class A / AB output !
In this situation, the class-D amplifier only take the role of power buffers !

