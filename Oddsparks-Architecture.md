## Disclaimer, dont judge
## Loc & LocCore module
We split the project into two core modules, **LocCore** and **Loc**. LocCore has the core code of the Lockstep (see below), Serialization and Networking.
## naming conventions
[https://github.com/Allar/ue5-style-guide](https://github.com/Allar/ue5-style-guide)
## Lockstep
Oddsparks is using a deterministic Lockstep. We separate everything between the **Simulation** and **Presentation**. In multiplayer all cients receive the same inputs of all clients and simulate the next frame. Since it is deterministic, all clients calculate the same result. That means no game objects need to be synchronized - only the initial savegame and a command for each frame.
### Simulation
The Simulation ticks with fixed 10 fps. For a frame to be allowed to tick, it needs a command from all clients. It will halt the simulation until that is the case. The clients send their commands to the hosting client which distributes them to all clients. The simulation has no visuals and will always run independet of where the player is (except regarding world generation).
The simulation actually distributes the single lockstep frame (ticking all SimulationActors) over the 100ms. In singleplayer the subticks is based on the current framerate, in multiplayer its 6 subticks.
### Presentation
The Presentation is not fixed and runs with the target framerate (normally 60fps or vsynced). It will interpolate the data from the Simulation to make movements smooth. The presentation will only be loaded around the players and handle the visual representation of the simulation objects. Meaning meshes, animations, vfx, sfx etc.
## FFixed & FFixed64
## Commands
## Desyncs
## Simulation vs Presentation
## SimulationActor
## Serialization & Savegame
## Input
## InputContexts
## UI
## Localization