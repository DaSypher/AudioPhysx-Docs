---
label: "Projectile flyby"
icon: rocket
order: 95
---

# Projectile flybys from a path segment

A flyby should occur because a projectile **passes close to the listener**, not simply because a weapon is fired. AudioPhysx takes a segment of the projectile's path and its travel speed, then estimates the closest approach to the listener. If the path is sufficiently close, the system can schedule a whizz and, where appropriate, a supersonic crack.

This separates the *gameplay calculation* from the *sound itself*. The Blueprint helper decides whether the projectile qualifies as a near miss and estimates when it should be heard. A MetaSound then selects your recordings and renders the left and right audio channels. You can test the calculation independently before trying to debug playback.

The Blueprint API provides **AP: Calculate Flyby**, which reports the closest point, distance, speed, intensity, arrival time and audible/shock flags. **AP: Play Projectile Flyby** adds the scheduling step. Its Boolean return indicates the request was accepted for scheduling, **not** that the sound has finished playing.

## Build the flyby sound

Create a **Stereo MetaSound Source** and add [AP: Flyby Wave Player](../metasound/playback-nodes/flyby-wave-player.md). In **Whizz Waves**, add several recordings of a projectile passing nearby. **Crack Waves** is optional and supplies the separate sharp layer when the world-side result requests a shock effect. Connect the node's **Out Left** and **Out Right** to the corresponding Source outputs.

<!-- IMAGE SLOT: site/static/images/graphs/graph-flyby-metasound.png -->

Before testing the Blueprint, expose five Float inputs on the MetaSound Source. They carry the calculated distance, speed, intensity, speed of sound and shock state. The world subsystem sets these controls before the sound starts, so their names must match exactly. You can find the full spelling in the expandable reference below rather than memorizing a long list while building the graph.

==- Exact MetaSound parameter names

- **`AP.Flyby.DistanceM`** → **Distance (m)** — closest pass in metres.
- **`AP.Flyby.SpeedMps`** → **Speed (m/s)** — projectile speed in metres per second.
- **`AP.Flyby.Intensity`** → **Intensity** — strength of the near-miss effect.
- **`AP.Flyby.SpeedOfSoundMps`** → **Speed of Sound (m/s)** — acoustic reference speed.
- **`AP.Flyby.Shock`** → **Shock** — requested shock-layer state, normally 0 or 1.

These names come from the current AudioPhysx flyby world subsystem. Spelling and capitalization are significant.

===

## Connect it to your weapon

For a hitscan shot, use the muzzle or trace start as **PathStart** and the impact point or maximum trace end as **PathEnd**. Pass the MetaSound Source as **FlybyMetaSound**. Projectile speed is measured in **metres per second**, the audible radius is measured in **metres**, and the path positions are Unreal world locations (normally centimetres). A fresh hitscan event usually has a path age of zero.

Call **AP: Play Projectile Flyby** once for that shot. First test a path that passes close beside the listener, then move the line outside your audible radius and confirm the helper no longer accepts it. Once the geometry behaves as expected, fine-tune the wave selection, level and spatialization.

<!-- IMAGE SLOT: site/static/images/blueprint/bp-flyby-hitscan.png -->

For physical projectiles, send actual successive movement segments instead of one imagined future path. If supplied, **ProjectileInstance** should identify the individual projectile rather than the weapon that fires it. This allows repeated segments of the same bullet to be handled without making unrelated bullets look identical to the scheduler. **PathAgeSeconds** describes how old the supplied segment is and affects the timing estimate.

The model is intentionally a believable game-audio approximation rather than a full aerodynamic solver. Test fast passes, different listener positions and repeated segments in a packaged game. If you need a single spatialized point source instead of stereo playback, use [Stereo to Mono](../metasound/qol-nodes/stereo-to-mono.md) at the end of your stereo processing chain.
