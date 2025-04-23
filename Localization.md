## How to add a language

- Make sure to setup your mod with [Getting Started](https://github.com/MassiveMiniteam/OddModKit/wiki/1-%7C-Getting-started)
- Open your CookRule and add all the StringTables in /LOC/Data/LocalizationTables/English/ and all subdirs

![image](https://github.com/user-attachments/assets/eac03b6a-0b01-439c-818a-04cf5e7ae226)

- Open the Localization Dashboard and select the "Game" Target, add your language like "Finnish" (hover over to see the ID, you need that later, here its "fi")

![image](https://github.com/user-attachments/assets/8557ad93-a9d7-4130-89b0-2aa89358b869)

- Press Gather Text

![image](https://github.com/user-attachments/assets/465f3a43-4270-4e13-8844-c08eb58b61d0)

- Translate it (you can use the Dashboard by clicking "Edit translations for this culture" or use .po files.
- Press Compile Text

![image](https://github.com/user-attachments/assets/20395c7e-1657-493d-b2b5-ee30d1420d24)

- In your ModBase add your language ID to the "Modded Languages" like **fi**
- Go to your packaging settings and select the language to package

![image](https://github.com/user-attachments/assets/7092da50-4860-425b-8b47-28998de2fa8d)

- Build your mod


## How to add your own strings

To add a text, just create a new StringTable in your mod directory, add the key and text. Press Gather in the localization dashboard and translate as usual
