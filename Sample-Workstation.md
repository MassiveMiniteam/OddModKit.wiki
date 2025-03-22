## Sample Workstation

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
- Open BP_S_SampleWorkstation
  - 