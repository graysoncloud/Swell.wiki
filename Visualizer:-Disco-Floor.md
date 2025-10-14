# Disco Floor Overview

### Overview
A set of tiles (or any shape), which illuminates and changes colors based on audio data. 
* Should work as a standalone visualizer

See [mood board](https://docs.google.com/presentation/d/1dGf1SVGNNxo5IYpHPNqlf0g9ob0No8LceXBY2vLzARk/edit?usp=sharing)

## Technical Details

### Formal Definition
* A 2D array of particles
* Particle properties are modified each frame, as a function of:
    * The particle's position within the array
    * The value of any designated Swell floats
    * The particle's previous value
    * The particle's neighbor's previous value (nice to have)
    * Combination thereof
* Modifiable particle properties:
    * Brightness (emissive strength)
    * Color
    * Size
    * Particle Shape (?)

### Blueprint Classes

AR_DiscoFloor
* The only designer-facing blueprint
* Where configuration happens

### Niagara Particle Systems

NG_DiscoFloor
* One-to-one relationship with AR_DiscoFloor (one per instance)
* Handles the logic for assigning each particle it's behaviors