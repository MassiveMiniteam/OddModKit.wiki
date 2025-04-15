## todo
## QuestManager
The QuestManager is a SimulationActorComponent that handles the quest progression in the game. 
- The QuestManager is a SimulationActorComponent that handles the quest progression of the game.
- Handles Accepting, Completing and Pinning Quests
- Has various getter functions to retrieve for example active or completed quests
- If a quest is accepted, the quest manager spawns a QuestInstance, an Actor that represents an active quest in the world.
- Has various useful events
    - OnQuestCompleted
        - Called when any quest was completed
    - OnQuestAborted
        - Not used in the game, but the functionality to abort quests is there. So this is called when a quest got aborted.
    - OnNewQuestAccepted
        - Called when a new quest is accepted
    - OnAnyQuestStepUpdated
        - Called when any quest step behavior was updated
    - OnUpdateAvailableQuests
        - Notifier event that’s called after accepting, completing or aborting any quest or unlocking any Unlockable. This is used to notify Quest Givers that there may be new quests available to them.

## QuestConfig

## QuestInstance

## QuestGiver



## Dialogs
## Unlockables