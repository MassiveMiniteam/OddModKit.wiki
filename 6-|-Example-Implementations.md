## Sample Workstation

In this step-by-step guide we show how to setup a new workstation with the Modkit.

- Create a new blueprint "BP_S_SampleWorkstation" inherting from "BP_S_Workstation_Base"
- Create a new blueprint "BP_P_SampleWorkstation" inheriting from "BP_P_Workstation_Base"
- Create a DataAsset "DA_Constructable_SampleWorktation" inheriting from "ConstructableConfig"
- Open DA_Constructable_SampleWorktation
  - Set "Display Name" and "Hover Information" to some text
  - Optionally you can set the "Icon"
  - Set the "SimulationActorClass" to your newly created simulationactor "BP_S_SampleWorkstation"
  - Optionally set a price (just set "Config" and "Amount", "Data" is not needed)
  - Set the "Category" you want the workstation to appear in the build menu
  - Check "IsUnlockedByDefault" to make the workstation avaiable from the beginning
  - In "Tags" add "UI.ShowInGlossary" to make it appear in the glossary
  - It should look like this now:<br>
![image](https://github.com/user-attachments/assets/116422b3-9f28-4357-8842-57f061534be9)

- Open BP_S_SampleWorkstation
  - Set the following values on the BP_S_SampleWorkstation itself:
    - Set "Constructable Config" to your created one "DA_Constructable_SampleWorktation"
    - Set "ObjectSize" to 2,2 - this is the base footprint of the workstation (2x2 grid units here)
    - In "Additional Cells" add 0,-1 - this is the additional tile for the output box
    - Set the "PresentationActorClass" to your presentation actor "BP_P_SampleWorkstation"