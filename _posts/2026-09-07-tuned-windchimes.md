---

layout: post
title: Tuning Windchimes
date: 2026-09-07
written: 2026-12-17
categories: portfolio
thumbnail: /media/2026/09/d13d021f-d573-4de1-8580-1ef8d759c9ab.JPG
---

{% include mathjax.html %}

### Processes

Mathematics, Metalwork.

![Windchimes hanging from a mushroom motif in front of a window, daytime sky and greenery visible in the background.](/media/2026/09/d13d021f-d573-4de1-8580-1ef8d759c9ab.JPG)

Isi came to me with her windchimes. They had all been cut to the same length, so lacked any musicality and sounded unpleasant at worst.

Changing the tone of an individual windchime is a simple matter of cutting the length, but tuning multiple requires some calculation and measuring.

We first determined the base frequency of the un-tuned chimes using a guitar tuner, and found it to be close to an A8. That is, the note 'A' on the western musical scale in the eighth octave.

A4 has been standardised in the west at 440Hz, or 440 cycles per second of high and low pressure air, or 'wiggles' entering your ears

In the equal-temperament system, the system usually used now, the relationship between notes is well-defined:

$$
f(n) = f_0 \cdot 2^{\frac{n}{12}},
$$

where $$n$$ is the number of semitones up (or down, if given as a negative number) from the well-defined base frequency $$f_0$$.

As we know A8 is four octaves up from A4, we can find its frequency $$f=440\cdot 2^4=7040\rm{Hz}$$.

We decided that a major scale would sound most pleasing, and picked five intervals: 1st, major 3rd, perfect 5th, major 7th, and the octave; or in semitones: 0, 4, 7, 11, and 12.

Thus the frequencies are computed as 7040Hz, 8870Hz, 10548Hz, 13290Hz, and 14080Hz.

Next, to correlate this to the length of the windchimes.

The natural resonant frequency of the chimes exists due to a standing wave travelling through the tube, reflecting off the end and constructively interfering with itself. Due to the symmetry of a regular sine wave, the standing wave is a quarter of a wavelength of its resonant frequency.

Visualise what would happen in a half- or a full-wavelength to understand why this is:
![Rough hand-drawn diagram showing the result of a reflected half, full and quarter wavelength constructively or destructively interfering.](/media/2026/09/standing_waves.png)
The reflected half and full waves destructively interfere, or cancel each other out, while a quarter wavelength constructively interferes, or amplifies the motion.

Recall from high-school physics:

$$
v=f\lambda,
$$

where $$v$$ is the velocity - or the speed of sound in that medium - of the wave, $$f$$ is the frequency and $$\lambda$$ is the wavelength. 

Note, I near perfectly regurgitated this formula from my National 5 physics, but took a little dimensional analysis to refresh myself and connect the units of frequency, velocity and wavelength:

$$
\rm{\frac{length}{time} = \frac{\cancel{wiggles}}{time}\cdot\frac{length}{\cancel{wiggles}}}.
$$


Taking $$v=6320\rm{ms^{-1}}$$ in aluminium, we computed:

|$$f$$(Hz)|$$\lambda$$(m)|$$\frac{1}{4}\lambda$$(m)|
|-|-|-|
|7040|0.898|0.224|
|8870|0.713|0.178|
|10548|0.599|0.150|
|13290|0.476|0.119|
|14080|0.449|0.112|

We then cut the windchimes to length, +- a mm, with a 60-degree chamfer.
