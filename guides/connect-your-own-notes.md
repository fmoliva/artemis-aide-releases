# Use your own notes (no team)

Use this when you are not joining a team project and want Artemis to use your own notes folder as its knowledge base.

## Option 1: Create a new project and bring your notes in
1. Choose **Create New Project** and fill in the project details, agent and environment.
2. On the **Knowledge** step ("Build Your Project Knowledge") pick how to bring notes in:
   - **Use Discovered**: use what Artemis found when it explored your application.
   - **Import Existing**: choose your notes folder with **Choose notes folder...**. Your folder is only read; copies are written to `knowledge/imported/` in the new project folder.
   - **Merge**: like Import, and discovered pages or workflows with the same name are added to the end of that note.
   - **Replace**: overwrites notes of the same name in `knowledge/` (a backup is kept).
3. The preview on the right shows what will be written. Continue to **Next**.

## Option 2: Connect an existing project or notes folder
1. Choose **Connect Existing Project** and pick the folder.
2. If it already has an Artemis project file, Artemis uses it as it is and changes nothing in it.
3. If it only has notes, Artemis sets up a new project folder that points at them. Your notes are only read.

## Change the notes folder later
Open **Projects**, choose **Change folder...**, then **Change notes folder...**. Pick the new folder and confirm. Nothing is saved until you confirm.

## Add and edit notes
Open **Project Knowledge** to read and edit notes. The agent reads them from disk, and your notes folder does not have to be open in any other app.
