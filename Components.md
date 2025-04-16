# Presentation Components

## AnimationPresentationComponent
You can map animation containers to GameplayTags<br>

![image](https://github.com/user-attachments/assets/39cfcc72-229e-4b7f-8934-0eb24179975b)<br>
Play and Stop via GameplayTag or container<br>

![image](https://github.com/user-attachments/assets/d2748887-ccb9-4852-82ca-788513d787c7)


## InteractionPresentationComponent

- Handles Primary and Secondary Interaction on Actors
- Interactions are implementated in UInteractionStrategy
- Determines whether outlines or other highlight effects should be applied

- Needs an OutlineComponent and an OnHoverComponent 
- Needs an InterationSimulationComponent as well on the related Simulation Actor

![grafik](https://github.com/user-attachments/assets/2e73a7cb-08a1-4ea3-be89-0c5ce7dacf34)


# Simulation Components

## PositionSimulationComponent
This holds position, gridposition and rotation for almost all actors.<br>
The GridAreaRegistrationStrategy defines how it registers to the grid, this is "Radius" for units like Sparks and "GridObject" for objects that have a footprint and register to grid cells.<br>
It also handles pushback of units.

## FactionSimulationComponent
This defines the faction of the object and hence if an enemy can or should attack this unit or object.

## RecipeProcessorSimulationComponent
Handles the crafting of recipes on workstations. Crafts a recipe if the needed items are in the input inventory and the output inventory can hold the result. 

## FactionSimulationComponent
Defines the faction of a Simulation Actor. 

![grafik](https://github.com/user-attachments/assets/d6a08b3e-7bf7-4d76-b637-b69d91e6feb8)

Determines whether a Simulation Actor is considered as attackable target by the other faction. 

## HealthSimulationComponent
Handles logic regarding the health of a Simulation Actor. The component does not store the health itself, but applies a Gameplay Effect that sets the related values on the StatsComponent. So, the current and max health values are actually stored on the StatsComponent. 


