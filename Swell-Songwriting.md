### Purpose
Like any expressive tool, Swell excels in some areas and lags in others. For anyone creating a song that is intended to showcase the capabilities of Swell, or anyone just trying to play to its strengths, this document will outline.

Audience: Swell song makers

# How does Swell process Audio?

The Swell Engine makes music data accessible to Unreal Engine at runtime. To answer “how to make a good Swell song”, I think it makes sense to start with what kind of data we’re dealing with. A comprehensive document on this subject can be found [here](https://github.com/graysoncloud/Swell/wiki/Translating-Audio-to-Video), but I've included a shorter introduction in this section as well.

At any given point in a song, there are 3 broad categories of data we can access: Volume, Frequency Distribution, and Onsets. This data can be queried from ANY track given to Swell, including “ghost tracks” that contain relevant audio data but aren’t audible in the song itself. A quick breakdown of each category:

### Volume
* Processed as a scalar (value from 0 to 1)
* Typically the cleanest / most accessible data for any given track
* Example: [Particle Demo 1 Fall 2025](https://drive.google.com/file/d/1Abk55wlpa-uICO3hKclZHdsYVsabvEvf/view?usp=drive_link)
* Potential uses: scale size of object, pulse color throughout a particle system, pulse fish-eye effect, anything else that you can think of that involves “pulsing”

### Frequency Distribution
* Relative volume of 48 different frequency bands (0-10hz, 10-30hz, …5000-6000hz, etc.)
* This array can be reduced or even turned into a single value, if we only care about a specific frequency range
* Example: [Particle Demo 2 Fall 2025](https://drive.google.com/file/d/1p2r7moeMK-R49M0E2oHFqjWctDhmhPYF/view?usp=drive_link)			
* Potential uses: particle system imitating the waveform, group of objects each of which pulses based on its assigned frequency range, individual object that pulses based on a specific frequency band rather than wholesale volume

### Onsets
* Detects when a note is played; true only on the frame when significant raise in volume is detected
  * NOTE: typically malfunctions on raw tracks, unless they're percussive in nature
* Use ghost tracks instead; just take midi data and trigger a sine wave for cleanest results
* No in-engine examples to showcase atm. It’s pretty similar to volume but requires extra development to turn the “true/false” into interesting behavior
* Potential uses: every time the cello is plucked, draw a line between two stars like a constellation. Every time we hit the kick drum, quickly rotate * the object 90 degrees 

# What audio qualities does Swell like?

_This section can offer firm guidelines for the initial ideation of your song, but as your song evolves, treat these guidelines more loosely so they don’t interfere with natural creativity._

Now that you know what types of data there are, and how they work, we can rephrase the original question: What elements make up a song that, when processed, will yield usable and interesting audio data?

QUICK NOTE: Making a song that you’re excited about and proud of is MUCH more important than fitting within these guidelines. My hope is that these ideas will provide good starting points when you’re planning and considering next steps, rather than present hoops to jump through.

### A central motif / ostinato
* I.E. Any repeating element that serves as the foundation for the song
* Rationale: A central musical idea allows me to focus on a single visualization element that everything else revolves around
* Examples:
  * [Joe Garston - Made 4 U (Official Video)](https://www.youtube.com/watch?v=xI5qoSG-MCI) The wobbly BA-BA synth that develops into the rhythmic / melodic synth is great. Super simple, catchy, enough development to keep it interesting, occupies a wide frequency range.
  * [deadmau5 feat. Chris James - The Veldt](https://www.youtube.com/watch?v=uiUAq4aVTjY) The repeating synth line is perfect. Feels complete on its own, but the other elements develop on top of it. My only note would be to use a synth that has a bit more character; something that evokes a more specific emotion
  * [Mk.gee - Untitled (Audio)](https://www.youtube.com/watch?v=wC-6a1CBE4M) Great for most of the previous reasons. This song is one of the best all-around examples of a good Swell song
* Extra notes:
  * Bonus points for any of the following: simple, ear-wormy, has variations, occupies broad full frequency range 

### Some supporting tracks with high dynamic volatility
* I.E. 2 - 3 core tracks that frequently oscillate between loud and quiet, that flesh out the rest of the core idea
* “Core” in the sense that they’re present in a good chunk of the song; they come and go in different sections though
* Rationale: tracks that frequently weave in and out of the mix can be made into similarly dynamic visual elements, which will keep the core visualization element (and music video as a whole) interesting
* Examples:
  * [Notaker - Shimmer [Monstercat Release]](https://www.youtube.com/watch?v=q-4GB6qpKHU) The drums, the little scream during the drop, the guitar that plays after the drop, and the twinkly background synths. All carve in and out of the mix nicely and at frequent intervals (when they’re active at least)
  * [Mk.gee - Untitled (Audio)](https://www.youtube.com/watch?v=wC-6a1CBE4M) This whole track is a giant weave of elements coming in and out, often multiple times per bar
* Extra notes:
  * Dynamic volatility works on a per-note basis! We can export separate tracks for each note an instruments plays, which yields tracks that have cleaner dynamic changes (especially if reverb is applied)
  * Dynamic volatility within a specific EQ band also works 
  * Tracks that are ear-wormy / fun to fixate on are great. I want the viewer to be able to “key in” to different parts of the song as they watch and listen
  * The dynamic volatility of the full song isn’t particularly consequential IMO; just the individual tracks

### Different interpretations of the core idea
* I.E. Swapping instrumentation, broadly applying audio effects, changing chords, or anything else to create new tones and moods
* Rationale: Exploring the same idea from different perspectives allows me to have fun with camera effects (tint, chromatic aberration, fisheye, etc.), lighting shifts, or global particle properties
* Examples:
  * [Justice - Muscle Memory (Official Audio)](https://www.youtube.com/watch?v=hCHWF1-tLqw) Starting at 1:00, we get a central idea, but every 30 seconds, it gets re-interpreted
  * [Little Spoon](https://www.youtube.com/watch?v=GV1DE0e91SM) Takes a back seat around 1:05, then becomes dramatic at 1:25, then brings back intensity with the drums by 1:55
* Notes:
  * Non-dynamic tracks that don’t fit into ideas (1) or (2) are still great; pads, strings, reverb, etc. 
  * We can put analogous instruments on the same track so they both control the same visual element
  * You or I can make ghost track(s) to identify what mood we’re currently in / its current strength. The best way to do so is to just copy in a sine wave, and automate the volume up / down based on the strength of the mood.

### Additional requirements:
* Stick to a single BPM and time signature
* Track should start on beat 1 of bar, but it can end wherever
  * I don’t like that this is a requirement. I wanted to add support for both, but I decided they’re nice-to-haves that can be added down the line when I don’t have a graduation date looming over me
* Only use licensed audio
* Since the end product will be a video, I’m hoping to put these videos up on YouTube, and want to avoid (or at least be aware of) copyright strikes and whatnot

# Additional Notes
* Doesn’t need to be longer than 2 - 4 minutes
* Proposals for how to visualize certain elements are helpful
  * This will help me understand the intention behind the song
* I highly encourage you to message me as you explore ideas, so we can hone in on ideas that are particularly good for Swell
* Any genre / tone is perfectly fine! The examples I provided are just my taste in music