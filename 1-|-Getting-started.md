![image](https://github.com/user-attachments/assets/80b72593-dbc9-4139-ad5e-268a7f675d2c)


## Install Visual Studio
- Download Visual Studio Community 2022 [https://visualstudio.microsoft.com/vs/community/](https://visualstudio.microsoft.com/vs/community/)
- Install the downloaded "Visual Studio Installer"
- Select and install these components:

![image](https://github.com/user-attachments/assets/21cefe48-ae83-431a-a9aa-65f86827d4f0)

## Install ue5.5.1
- Download the Epic Games Launcher [https://www.unrealengine.com/en-US/download](https://www.unrealengine.com/en-US/download)
- Install the downloaded "Epic Games Launcher"
- Start Epic Games Launcher
- Login or sign up
- Install the latest 5.5 engine

![image](https://github.com/user-attachments/assets/98ade530-5d89-458e-9971-9eb7b35369c3)

- Launch the engine once to install prerequisites


## Clone or Fork Repo
- clone the repo

## Generate Solution
- Right click the "Loc.uproject" and select "Generate Visual Studio project files"

![image](https://github.com/user-attachments/assets/ccaf90bf-c0a2-4635-ad24-6f36e5bdbbfa)

- Wait until it finishes, this should complete without errors and should create a "Loc.sln" solution file<br>

![image](https://github.com/user-attachments/assets/f51621dc-23cf-4cf2-ba68-e5c1f6e63963)

- This may take several minutes to complete.

## Setup Steam
- log into steam
- install Oddsparks

If you want to launch and test your mod directly over steam, add these launch options:
- "-EnableLoggingInShipping" 
- "-ModsDir="Path/To/Your/Modkitfolder/saved/stagedmods/upload"

![grafik](https://github.com/user-attachments/assets/8f5746d6-3b5c-42e2-b164-a5b97cd5c639)

You can also start the game via the "Launch Game" Button from the Builder Utility Widget inside Unreal. The game will then start with the right launch options.

![grafik](https://github.com/user-attachments/assets/24f23fc3-41d4-4bb5-b5d1-7576513a460c)


## Start Project
 - if the file extension is not recognized, kill the Epic Games Launcher and restart it to get the popup:

![image](https://github.com/user-attachments/assets/3ce9af60-bde9-4457-81bb-f1a76c01f4b8)

- Run "run.bat" to open Unreal<br>
If it doesn't work, you probably need to add your engine folder [UE-Dir]/Engine/Binaries/Win64 to your path environment variable

- Build missing modules<br>

![image](https://github.com/user-attachments/assets/6f25166c-031c-4c56-b6d4-27f850a8c175)

- Wait until Unreal opens
- Oddsparks should be shown as running in steam now

## Setup Editor
- Find "EUW_Builder" in the Content Browser under /Content/Editor/EUW_Builder, right click it and select "Run Editor Utility Widget"<br>

![image](https://github.com/user-attachments/assets/2794759b-4a99-45c1-815b-aeed40166e9d)

- Dock it - this is the main editor tool to build mods

![image](https://github.com/user-attachments/assets/05d03271-3e37-49e9-93c1-baf71e730868)

- Go to the ModKit Developer Settings by clicking the "Open Settings" button in the Mod Builder Window

![image](https://github.com/user-attachments/assets/1edf0184-23e5-4160-be77-997be5328ea8)

- Set the "Oddsparks Steam Directory" to your Oddsparks installation directory

## Create New Empty Mod
- Create a new folder under /Content/Mods/ for example "TestMod" <br>

![image](https://github.com/user-attachments/assets/4cb2285b-16fc-4c50-9c65-5c9392c25bd3)

- In the folder, create a new Blueprint of type "ModBase" and call it "ModBase"<br>
Make sure to pick the top "ModBase", the other below are from other Mods!<br>

![image](https://github.com/user-attachments/assets/49ee50e6-d65b-4dfe-bb21-8826b4c3cb10)
![image](https://github.com/user-attachments/assets/7267eb87-786b-408d-838f-d77ff472713b)

- Create another Blueprint of type "Mod Simulation Actor" and name it "BP_S_TestMod"
- Open it and override the function "OnSimulationBegin"

![image](https://github.com/user-attachments/assets/83d45049-44af-41ba-b46b-674d3269c01a)

- Not needed but always a good habit to add a parent call<br>

![image](https://github.com/user-attachments/assets/0c4ff70f-ef9b-4786-99b5-592969b462a9)

- Add a print string like this

![image](https://github.com/user-attachments/assets/6f201cc6-4382-4a0e-a0f7-4f4c430330f6)

- Open your "ModBase" and add your BP_S_TestMod to the "Mod Simulation Actor Classes"

![image](https://github.com/user-attachments/assets/64150dd0-1478-4293-9278-af4bd332b1c7)

- Create a new DataAsset to the folder of type "PrimaryAssetLabel" and call it "CookRule_TestMod"

![image](https://github.com/user-attachments/assets/e9a3ca64-6e7d-4e90-a8e0-6a62d3c22844)


- Set the values as follows, choose a ChunkID that is >= 10

![image](https://github.com/user-attachments/assets/b2d6c026-fc30-4e54-a1df-d4e403465e0b)

- Go to the ModKit Developer Settings by clicking the "Open Settings" button in the Mod Builder Window
- Add a new Entry to the "Mod Definitions" and fill in as follows

![image](https://github.com/user-attachments/assets/43d870e3-5160-4717-8113-3ac00e6d53e4)

- Make sure to choose the previously chosen ChunkId and that "ModId" and "Manifest.Id" is the folder name of your mod
- Click the "Refresh" button in the Mod Builder Window
- Your mod should show up like this:<br>

![image](https://github.com/user-attachments/assets/4671d96b-c6ea-448f-af82-f68c7361874c)

- Press "Build" to build your mod, this might take a bit of time initially (there might be quite a few warnings related to our dummy file system)
- When it finished, start the game by pressing the "Launch Game" button in the Mod Builder Window
- Select "Mods" in the main menu, enable your mod and click "Accept"<br>

![image](https://github.com/user-attachments/assets/c40d07af-f198-4312-9de7-7f45c3bd45ed)

- Launch the game and load a game or start a new one.
- Check the log at `%localappdata%/Loc/Saved/Logs/Loc.log`
- Observe that the log is printed<br>

![image](https://github.com/user-attachments/assets/4e818d76-6a30-4434-b0a4-1c72cddfa662)


## Upload Mod
- Make sure steam is running and with the editor open shows "Oddsparks" as running (dont actually start it)
- Make sure you agreed to the terms at [workshoplegalagreement](http://steamcommunity.com/sharedfiles/workshoplegalagreement)
- Click "Create Steam Item" this should create the steam item in the workshop
- Click "Upload To Steam" and select "Build before" if you want to rebuild (or if you havent yet)

![image](https://github.com/user-attachments/assets/a24fae31-a240-4d76-b479-1800f0a7c7a3)

- Click "Upload", your mod should show up here [Workshop](https://steamcommunity.com/workshop/browse/?appid=1817800&browsesort=trend&section=readytouseitems)
- If you want to make your mod public you can switch the visibility in steam to public

## Done
- Continue by reading:
  - [[Dummy Assets|Dummy-Assets]]
  - [[Mod Architecture|Mod-Architecture]]
  - [[Oddsparks Architecture|Oddsparks-Architecture]]