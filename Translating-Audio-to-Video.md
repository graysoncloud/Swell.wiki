Audience: VFX artists & composers

# How does Audio Trigger a Visual?
In the Swell Engine, we can think of audio as the input, and visuals as an output. To ensure that composers, artists, and users in general understand how this translation occurs, this first section will lay out the methods by which audio enacts visual changes (the how). The second section will lay out the types data we can then use to dictate specific behaviors (the what).

### Chaining (continuous)
Continuously updating the parameters of a visual element, based on some variable in the Swell Manager
* Example: A cube that expands / contracts based on the volume of the song
* Temporality: Continuous
* Implementation: Audio Reactors pass a **swell float identifier** into the SwellManager, and use the outputted value to update some property each frame.

### Onset Triggers
Triggering a behavior, when the Swell manager detects that a note has been played (jump in volume)
* Example: A volcano that spews lava particles for a few seconds, when the crash symbol plays
* Temporality: Discrete
* Implementation 1: Swell Manager uses **NRT Analysis File** to automatically determines onsets, based on a configurable settings file, and triggers function in configured Audio Reactors. Inconsistent for non-percussion.
* Implementation 2: **Custom Implementation** in the Swell Manager. Not currently configured.

### Interval Triggers
Triggering a behavior, when we reach a certain beat within a measure or measure within the song
* Example: A circle of lights, different ones are illuminated on each beat
# Temporality: Discrete
# Implementation: FMOD sends event to Swell Manager, which then triggers function in configured Audio Reactors. Partially implemented.

### FMOD Timeline Triggers (discrete)


# Available audio data
This information can be used to dictate the behavior of triggers discussed above.

## Swell Data:

## Volume

## Frequency Strengths (Array)

## Beat Number

## Measure 


# Complex Triggers:
- Triggers on beat, if volume > .5
- Triggers on onset, if beat % 4 = 3
- Chain, if volume > .5




