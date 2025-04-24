## StateMachine

The **UBTStateMachineComponent** is our StateMachine. It provides functions to transition to states, ticks behavior trees and handles StateGroups.

## StateGroups

A StateGroupMapping is a DataAsset and an abstraction around StateGroups. GameplayTags are mapped to a StateGroup asset. This enables that for example the attack state of an enemy can be different but the implementation just jumps to the StateGroup marked as _AI.StateGroup.DefendSelf_.
The UBTStateMachineComponent holds a reference to the used StateGroupMapping and provides functions to transition to a StateGroup tagged with a certain GameplayTag.

A StateGroup chooses the actual State that will be transitioned into by going in order through a list and checking for conditions. This for example handles what a Spark does when it lands after a throw. Like attacking an enemy when there is one nearby, harvesting or picking up an item.

## BehaviorTrees

We tick our own behavior trees to make them deterministic. 

They still use the normal BehaviorTree but you need to use our **LocSequence**, **LocSelector** and **LocWait**. Decorators are supported when they inherit from BTDecoratorBlueprintBase. Tasks need to inherit from BTTaskLocBlueprintBase.

![image](https://github.com/user-attachments/assets/b7dc94c3-3ff6-4a27-bf84-5d34a2ab170b)

## States
## Pathfinding
## GridMovement