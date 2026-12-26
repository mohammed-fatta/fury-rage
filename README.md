<p align="center">
  <img src="media/banner.jpg" alt="Fury Rage: a pack of Swarmers and two Bruisers charging down a neon-lit 1960s street" width="100%">
</p>

<h3 align="center">You are the experiment that failed. Take it out on the ones that didn't.</h3>

**Fury Rage** is a first-person melee roguelike for PC. You play Chad, a 2.5 metre lab reject in a shredded 1960s suit and snapped steel cuffs, loose in a city full of the lab's other mistakes. Punch them, kick them through windows, grab one out of the air and throw it into the rest. Every hit feeds your rage: a full meter makes you hit harder, and your biggest moves burn it. Die, and you start again from wave 1.

## The monsters

<p align="center">
  <a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/swarmer-pack.mp4"><img src="media/swarmer-pack.gif" alt="A pack of Swarmers circling and leaping" width="100%"></a><br>
  <b>Swarmer.</b> All mouth. Never alone. When the throat lights up, it is about to leap. (<a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/swarmer.mp4">One, up close</a>)
</p>

<table>
  <tr>
    <td width="50%"><a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/bruiser.mp4"><img src="media/bruiser.gif" alt="The Bruiser punching with burning fists" width="100%"></a></td>
    <td width="50%"><a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/roller.mp4"><img src="media/roller.gif" alt="The Roller turning edge-on and rolling" width="100%"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Bruiser.</b> A boxer with fists bigger than his head. The burning one is coming for you.</td>
    <td align="center"><b>Roller.</b> Test subjects melted into one ring of flesh, with a calm face in the middle that never spins.</td>
  </tr>
</table>

<p align="center"><sub>Blender renders. Click a clip to download the full video.</sub></p>

## The city

![The whole street at dusk](media/city-street.jpg)

One street, about 600,000 triangles: a theatre, a diner built to walk into, a parking garage, an elevated train, wrecks, neon and wet asphalt.

| | |
|---|---|
| ![Monsters around the bench and dumpsters](media/city-monsters.jpg) | ![Rosie's diner behind a burning wreck](media/city-diner.jpg) |

![Looking back up the street past a yellow taxi](media/city-taxi.jpg)

<sub>Blender renders, next stop Unreal.</sub>

## The fight

<p align="center">
  <a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/gameplay.mp4"><img src="media/gameplay.gif" alt="First-person gameplay on the city street: lava, explosions, kicks and riding a monster" width="100%"></a><br>
  <sub>Real gameplay in Unreal, recorded 26 December. The monsters here are still stand-ins for the models above. <a href="https://github.com/mohammed-fatta/fury-rage/raw/main/media/gameplay.mp4">Download the 30-second cut with sound</a> (flashing lights).</sub>
</p>

## Built so far

- **Rage and combos:** punch, uppercut, kick, grab, slam and throw, plus ground pound, thunderclap, charge and an air dropkick
- **15 kinds of monster**, up to the Landmark, a walking building you climb to bring down
- **12-wave runs** with a new upgrade to pick between waves
- **8 weapons**, from a spike hammer to an electric sword and a lamp post, each with levels and tricks
- **45 items** with 30 secret combinations
- **A street that fights back:** exploding cars, electrified puddles, falling power lines, breakable windows
- **More than 500 automated in-game checks passing**, and a bot that plays full runs from wave 1 to 12
- **Fast:** first playable on 22 December 2026, 80 saved builds by the 26th

The new look is already going into the engine. Same corner, in Unreal:

![The same street corner in Unreal, before and after the new look](media/street-corner-unreal.jpg)

## Tech

Unreal Engine 5.9, C++, Blender.

Fury Rage, including its code, was built with AI assistance (Claude) under my direction.

This is a showcase. The game's source is not in this repository.
