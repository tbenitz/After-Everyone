# After Everyone · Blackout

[Play in Chrome](https://tbenitz.github.io/After-Everyone/) · [Asset and engine credits](CREDITS.md)

At 7:12 the whole county vanished. Six days later, the phone in your sister’s café starts ringing.

## First steps

Choose **Begin Blackout** and walk straight toward June Café. The doors open automatically. Follow the amber diamond to the breaker on the back wall, press **E**, then turn on the breakers that add up to 12 A.

You can walk out the same way you came in. Stand close to the red sports car and press **E** to drive. The mini-map shows a suggested street route. The arrow points directly toward the destination. Press **M** for a larger map or **J** to check your next task.

## Controls

| Keys | Action |
| --- | --- |
| W A S D | Walk, steer, accelerate or reverse |
| Mouse | Look around or orbit a vehicle. Drag if the pointer is unlocked |
| Arrow keys | Move and turn without capturing the mouse |
| I and K | Tilt up and down on foot |
| E | Interact with an object, use stairs, get in or leave a stopped vehicle |
| Shift | Run on foot or boost a vehicle after restoring transit power |
| Space | Jump, brake or pull the generator starter |
| C | Switch between chase, road and high driving views |
| T | Start or cancel an eight-gate time trial outside the rescue run |
| M | View the map, set a custom destination or reset your pin |
| J | Read your journal, review keepsakes or replay a completed ending |
| F and H | Toggle light or sound the horn |
| P | Pause, change graphics, time or weather |
| V and U | Toggle sound or hide the HUD |
| R | Recover on a nearby road or near the floor entrance |

## The rescue

Eight chapters lead from a café blackout to a risky decision at Kestrel FM. Retrieve a trauma kit, drive the emergency relay route, find June in room 206, start a generator and reconnect the county grid. The 50-second relay challenge is optional. Finishing after the timer still advances the story.

Restoring clinic power grants a spare cell and a ground-floor search in daylight. Restoring transit power unlocks faster driving and sends you to the third floor at night. Gather three anchors from keepsakes and bonus cells to unlock a third ending. You can continue exploring the empty county after the ending. The ending itself is told in text.

## The county

Kestrel is a 15.36 km square procedural world. Its twelve building types combine six basic interior plans, alternate room functions, photographed materials and different storefronts. Layouts and architectural parts recur. Street-level interiors occupy the building footprint in the same 3D world as the sidewalk. The game prepares the nearest interior as you approach, with no separate scene or transition at the front door. Upper floors use a stairs menu. Windows use scenic textures. All nine vehicle types can be driven, with simplified handling and exterior models.

## Performance and saves

Use Chrome with WebGL and graphics acceleration. Press **P** and select **Performance** to reduce detail and turn off sun shadows. Automatic resolution adapts during play. Nearby blocks use instancing. The renderer skips street geometry when the doorway is out of view from inside.

Blackout starts a separate campaign and leaves the earlier recorder-story save untouched. The game stores progress, parked vehicles, settings and trial records in IndexedDB when available. Online and offline saves are separate. Clearing site data erases local saves. The trial itself, puzzle inputs and custom map pins reset on reload.

The static edition uses index.html, game.js, images.js, models.js and extras.js in the same directory. All game resources are bundled. No account or game server is required.
