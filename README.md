# After Everyone

[Play in Chrome](https://tbenitz.github.io/After-Everyone/) · [Asset and engine credits](CREDITS.md)

The coffee is still warm at June Café. The last bus is standing in the street with nobody at the wheel. Follow eight recordings across Kestrel County to find out where everybody went.

## First steps

Click **Start exploring**. Face the amber diamond above the café entrance, walk to the door and press **E**. Inside, go to the little orange recorder on the floor and press **E** again. Its signal gets faster as you approach. Press **Return to street** after reading, or look behind you for the exit. Get close to the red car and press **E**. The map is north-up.

| Keys | Action |
| --- | --- |
| W A S D | Walk, steer, accelerate or reverse |
| Mouse | Look around or orbit a vehicle. Drag if the pointer is unlocked |
| Arrow keys | Move and turn without capturing the mouse |
| I and K | Tilt up and down on foot |
| E | Use doors, stairs and recorders, drive or leave a stopped vehicle |
| Shift or Space | Run or jump on foot. Space brakes in a vehicle |
| C | Switch between chase, road and high driving views |
| T | Start or cancel an eight-gate time trial in a vehicle |
| M | Map, route, custom destination or reset pin |
| J | Read recovered recordings and optional memories |
| F and H | Toggle light or sound the horn |
| P | Pause, controls, graphics, time and weather |
| V and U | Toggle sound or hide the HUD |
| R | Recover on a nearby road or return to the lobby |

## The world

Explore a 15.36 km square procedural road network with city centers, wooded blocks, residential streets, garages and public buildings. Every building has a front entrance and furnished floor layouts. Entering a door or using stairs switches to a separate interior. Every parked vehicle can be driven. The nine vehicle types have distinct handling, with a road camera instead of modeled cockpits. The vehicles use static body meshes, with simplified suspension, wheels and collisions.

Search for 12 optional memory texts. Finish the story to see one of two endings and continue exploring. You can replay the choice in the journal. Recordings are presented as text with synthesized radio sound effects. The trial clock only runs during play. The trial itself and custom map pins reset on reload.

## Performance and saves

Use Chrome with WebGL 2 and hardware acceleration. Performance mode reduces detail and turns off sun shadows. Automatic resolution adapts as you play. The game stores progress, parked vehicles, settings and trial records in IndexedDB in the current browser. Online and file copies have separate saves. Clearing site data erases the save. The game does not require an account or game server.

The static version uses index.html, game.js, images.js and models.js together. The renderer uses repeated geometry, vegetation cards and a moving window of nearby blocks. Architecture and road layouts are procedural. Source assets from all four collections are listed in the credits.
