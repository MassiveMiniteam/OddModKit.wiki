## todo
## QuestManager
The QuestManager is a SimulationActorComponent that handles the quest progression in the game. 
* Handles Accepting, Completing and Pinning Quests
* Has various getter functions to retrieve for example active or completed quests
* If a quest is accepted, the quest manager spawns a QuestInstance, an Actor that represents an active quest in the world.
* Has various useful events
    * OnQuestCompleted
        - Called when any quest was completed
    *  OnQuestAborted
        - Not used in the game, but the functionality to abort quests is there. So this is called when a quest got aborted.
    *  OnNewQuestAccepted
        - Called when a new quest is accepted
    *  OnAnyQuestStepUpdated
        - Called when any quest step behavior was updated
    *  OnUpdateAvailableQuests
        - Notifier event that’s called after accepting, completing or aborting any quest or unlocking any Unlockable. This is used to notify Quest Givers that there may be new quests available to them.

## QuestConfig
A quest config defines how a quest is played out and visualized in the game. It determines when it becomes available, who ist the quest giver, which steps need to be completed and what the player rewards are. 

Important configurations are:

*  Prerequisites
    - Prerequisites that have to be met, before the quest can be accepted/becomes available. It is an array of Unlockable Configs that have to be unlocked first.
*  Quest Step Behavior Classes
    - Steps that need to be completed to finish the quest. However, some quest step behaviours only contain logic and are invisible to the player
*  Reward Items
    - Items that get added to the player inventory when the quest is completed.
*  Reward Unlockables
    - Data Assets that are unlocked when the quest is finished (Can be recipes, other prerequisites or tier unlockables)

## QuestInstance

## QuestGiver



## Dialogs
## Unlockables