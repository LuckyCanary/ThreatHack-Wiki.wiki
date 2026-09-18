# Perception

**Perception** controls awareness rather than direct damage. Effective Perception is the actor's intrinsic value plus equipment and applicable Veiled Path bonus, clamped to **1–6**.

## Sight

Normal actor sight uses a base range plus `effective Perception - 2`. The same bonus shifts the player's dark/personal FOV radius and maximum FOV radius.

## Hearing

Perception also modifies how far noise can be investigated. Each point above/below baseline Perception 2 changes effective hearing radius by **2 tiles**. Noise with authored radius at least 4 also receives an investigation floor based on a base radius of 10, adjusted by the same Perception bonus.

See [[Noise|Noise]].

## Searching

Search uses:

`radius = clamp(3 + effective Perception - 2, 2, 6)`

Only locations with line of sight are searched. See [[Searching|Searching]].

## Practical skills

Perception contributes to trap-disarm and lockpick checks alongside Precision and trained skill rank.

## Equipment examples

[[Hunters-Hood|Hunter's Hood]] and [[Ring-of-Vigilance|Ring of Vigilance]] each add Perception. Faith effects can also change effective Perception.

## See also

- [[Attributes|Attributes]]
- [[Practical-Skills|Practical Skills]]
- [[Searching|Searching]]
