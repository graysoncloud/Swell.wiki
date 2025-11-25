### Purpose

In the Swell Engine, we can think of audio as the input, and visuals as an output. To ensure that composers and artists understand how this translation occurs, the first section will lay out how visual changes are prompted, and the second section will lay out how visual changes are parameterized.

Audience: VFX artists & composers

### Terms
* **Audio Reactor**: A class, containing core logic for audio reactivity, from which all audio-reactive elements Swell derive
* **Temporality**: Whether an event happens once (discrete) or constantly (continuous)
* **Queue Tracks**: A track containing audio data that isn't present in the song, but which contains useful information for Swell
* **Swell Float**: Floats are numbers with decimal capability. The Swell Manager contains many different kinds of floats that can be used for the effects listed below
* **Swell Float Identifier**: A small bundle of data the describes what float we're looking for, essential an "ID card" of what we're looking for

# How does audio trigger visual changes?


### Chaining
Continuously updating the parameters of a visual element, based on some variable in the Swell Manager
* Example: A cube that expands / contracts based on the volume of the song
* Temporality: Continuous
* Implementation: Audio Reactors pass a **swell float identifier** into the SwellManager, which returns a value, typically ran once per frame. Complex, custom variables can be set up through a Swell Module (see below)
* Notes: **Queue tracks** are very useful here for custom behavior

### Onset Triggers
Triggered when the Swell manager detects that a note has been played (jump in volume)
* Example: A volcano that spews lava particles for a few seconds, when the crash symbol plays
* Temporality: Discrete
* Implementation 1: Swell Manager uses **NRT Analysis File** to automatically determines onsets, based on a configurable settings file, and triggers function in configured Audio Reactors. Inconsistent for non-percussion.
* Implementation 2: **Custom Implementation** in the Swell Manager. Not currently configured.

### Beat / Measure Triggers
Triggered when we reach a certain beat within a measure or measure within the song
* Example: A circle of lights, different ones are illuminated on each beat
* Temporality: Discrete
* Implementation: FMOD instance detects intervals, sends event to Swell Manager, which then triggers function in configured Audio Reactors. Partially implemented.

### Custom Triggers
Triggered when Swell reaches a manually-placed marker within the FMOD timeline (DAW-like interface)
* Example: Shift the lighting and colors of the video gradually when we hit a new song section w/ different vibe
* Temporality: Discrete
* Implementation: FMOD instance detects markers, sends event to Swell Manager, which then (not implemented) triggers function in configured Audio Reactors.
* Notes: Usually aim to have, at most, 1 - 3 of these in a song. Save for bigger moments and section transitions

# How do we configure the behavior of the methods above?

### Raw Data Types
The four types of data we directly access from the Swell Manager (from an Audio Reactor) are:
1. Volume (float, per track)
1. Frequency Strengths (array of floats, per track)
1. Beat Number (int, singular)
1. Measure (int, singular)

With these data, we can:
* Achieve simple effects via chaining
* Configure discrete triggers to run conditionally (based on some identified data)
* Configure discrete triggers to run parameterized behaviors

This should be satisfactory for many visual effects, but there's one last step to flesh out this system.

# Swell Modules

**Swell Modules** are a type of data structure that are responsible for managing custom variables for an individual song. They allow us to turn the simple data mentioned above into complex forms. 

For any given UE5 "level", there is exactly one song, and one module for that song. Modules are mostly blank blueprints since they are designed to be configured. The core functionality they share is that, each frame, the Swell Manager will call an "update"-style function within the module, which will run any calculations you've configured and add those variables to the Swell Manager's custom variable array.

Given the potential commonalities between different modules for different songs, it is highly recommended to write reusable functions within a blueprint function library. A folder containing these is stored in the base "Blueprints" directory.

