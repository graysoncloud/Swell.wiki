Audience: VFX artists, composers

### Purpose
The goal of this document is to create categories for the tracks that make up a song, from an audio processing perspective. I will borrow common composition phrases like "bass" and "lead" and redefine them in the context of Swell's processing.

My hope is, with these categories in mind, VFX artists can create effects for specific track types, with a better expectation of what the data for these tracks will look like. This will also give composers a better idea of how their songs will be processed, potentially providing direction to their composition process.

### Terms
_To define tracks, we will be using the following terms:_
- **Presence**: Does the track play consistently throughout the song?
- **Dynamic Volatility**: How frequently / much does the track volume change (within standard interval)
- **Onset Frequency**: How often does the instrument play new notes (within standard interval)
- **Onset Strength**: When a new note is played, how significant is the resulting change in volume?
- **Phrase Variability**: Does each phrase contain the same notes in the same position?
- **Frequency Occupancy**: Which frequency ranges does this track occupy?
.

# Categories
_Note that these categories aren't mutually exclusive. That said, tracks should belong to one more than the other._

### 1. Focal Point
- **Definition**: Central characteristic element of the song
- **Example**: N/A. Can be melodic, chordal, or rhythmic
- **Presence**: Nearly constant
- **Dynamic Volatility**: Frequent jumps from mid to high volume
- **Onset Frequency**: High
- **Onset Strength**: High
- **Phrase Variability**: Low
- **Frequency Occupancy**: Focused, mid–high
- **Swell Implementation**: Visual should similarly be a focal point: take up a good portion of screen space, and be interesting enough to capture attention throughout the whole song. Tracking individual notes, to add depth to the visual, is highly encouraged. Using beat / measure in the visual's logic should help as well.

### 2. Harmonic Foundation
- **Definition**: Core elements that provide tonal context to rest of the song
- **Examples**: Baseline and chord tracks
- **Presence**: Common, except for build-ups / lulls
- **Dynamic Volatility**: Low to Medium 
- **Onset Frequency**: Medium (usually once or twice per measure, unless its also a rhythmic element)
- **Onset Strength**: Low to Medium
- **Phrase Variability**: Low
- **Frequency Occupancy**: Lows to Mids
- **Swell Implementation**: Visual should be simple and help establish the "tone" of the scene. Doesn't need to be particularly attention-capturing; focus more on just setting a mood. Tying the effect to chords (either through individual note tracking, or via queue tracks) should help with this a lot. Arguably the best track for chaining to global effects (camera effects, lighting).

### 3. Harmonic Overlay
- **Definition**: Expressive tonal elements that build off of the harmonic basis. Includes percussive tracks that don't necessarily drive the rhythm 
- **Examples**: leads, accent guitar, arps, orchestral voicing. Anything melodic, counter-melodic, harmonic, etc.
- **Presence**: Variable (may be omnipresent, or come and go)
- **Dynamic Volatility**: Medium to High
- **Onset Frequency**: Medium to High
- **Onset Strength**: Medium to High
- **Phrase Variability**: Variable
- **Frequency Occupancy**: Mids to Highs
- **Swell Implementation**: Similar to the focal point, with less emphasis on consistency. Visuals should be flashy and invite attention, but not be so interesting and constant that they become the focal point. This is the broadest category, so its a great place to "world build" (flesh out the core ideas of the scene).

### 4. Rhythmic Foundation
- **Definition**: Any element that drives the song's rhythm (tonal or not). Can overlap with Harmonic Foundation
- **Examples**: Base drum, piano / guitar / vocal chops / similar hybrid track that drives rhythm
- **Presence**: Common, except for lulls 
- **Dynamic Volatility**: Very High
- **Onset Frequency**: Very High
- **Onset Strength**: Very High
- **Phrase Variability**: Low
- **Frequency Occupancy**: Lows - **LowMids
- **Swell Implementation**: Visual should visually establish rhythm of the song, recognizable even if the audio weren't playing. Doesn't need to be flashy, but should be consistent and visible. Good place for camera effects.

### 5. Rhythmic Accent
- **Definition**: Percussive elements that build off of the rhythmic foundation.
- **Examples**: Hi-hats, toms, fills, risers, hybrid tracks like mentioned in previous section
- **Presence**: Variable
- **Dynamic Volatility**: Very High
- **Onset Frequency**: Very High
- **Onset Strength**: Very High
- **Phrase Variability**: Medium - High
- **Frequency Occupancy**: Mids - Highs
- **Swell Implementation**: Similar to harmonic overlay- flashy but not so much that it dominates the focal element. High dynamic volatility means these elements will grab attention well, probably even better than harmonic overlay elements. Another good place for camera effects, especially the more attention-grabbing ones. Glitch / stutter effects would look cool here.

### 6. Atmosphere & Texture
- **Definition**: Adds space, depth, ambient texture
- **Examples**: Anything ambient (pads, choir, reverb-y tracks), non-percussive SFX, drones
- **Presence**: Variable (SFX are sparse, ambient tracks are more consistent)
- **Dynamic Volatility**: Low
- **Onset Frequency**: Low
- **Onset Strength**: Low
- **Phrase Variability**: N/A
- **Frequency Occupancy**: Variable; typically Mid - **Highs
- **Swell Implementation**: Audio data isn't particularly useful. Can use note tracking or queue tracks instead, but these kind of effects should probably be done with the harmonic foundation elements instead. I would say this category isn't something worth developing for explicitly. At most, for SFX, could just put manual triggers in FMOD to start playing a visual that corresponds to the SFX.

