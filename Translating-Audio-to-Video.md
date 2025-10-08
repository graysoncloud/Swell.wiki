Audience: VFX artists & composers

Within the Swell Engine, audio determines visuals. The point of this document is

### How audio triggers visuals
There are four main methods, detailed below.

## Chaining (continuous)

## Onset Triggers (discrete)
(NRT file vs hand-implemented)

## Interval Triggers (discrete)
(beat, measure)

## FMOD Timeline Triggers (discrete)


### Available audio data
This information can be used to dictate the behavior of triggers discussed above.

## Swell Data:

## Volume

## Frequency Strengths (Array)

## Beat Number

## Measure 


### Complex Triggers:
- Triggers on beat, if volume > .5
- Triggers on onset, if beat % 4 = 3
- Chain, if volume > .5




