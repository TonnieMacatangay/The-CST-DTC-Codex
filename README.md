# Introduction
This is a collection of notes taken for the British Columbia Institute of Technology (BCIT)'s Computer Systems Technology (CST) program (Term 2 onwards).

If interested, you must use Obsidian MD to view the notes, as links are not guaranteed to work without it. Install the items listed under "Requirements" below. Then, navigate to the term's `Start_Here.md` file to browse the notes for that term.

Quick reference: [Click here to start with Term 2 notes](/Term_2/Start_Here.md).

# Requirements
## Installation Requirements
1) First, `git clone` this repository locally, on your device. Then, download Obsidian MD.
2) [Obsidian MD](https://obsidian.md/) is used to view the markdown files in this repository. Once installed, a prompt with "Open folder as vault" will appear. Click the `Open` button and select this folder that you just cloned. You should now be able to read all the markdown files in the repository. You will also need these plugins:
3) [Excalidraw Plugin](https://community.obsidian.md/plugins/obsidian-excalidraw-plugin) is the only mandatory plugin required to work with some of the markdown files in this repository.
	1) Settings -> Community plugins -> Allow community plugins and click the `Exit Restricted mode` button
4) The only important setting to change is to go to:
	1) Settings -> Files and Links -> Disable `Use [[WikiLinks]]`. 
	This way, our links can work if people visit the notes through GitHub.

## Setup and Settings
Once you have Obsidian downloaded with the Excalidraw plugin, you should be able to view the `.md` files inside this repository. However, you may want to further customize your Obsidian Vault. You can [read more here](/Extras/Customizations.md) for optional customization.

Notice the `.gitignore` file. Included are `.obsidian` which will hold your personal themes, hotkeys, etc. and `.trash` for anything you delete on your end. Ensure neither directory is pushed to this repository so others that pull don't get their themes, etc. changed (and don't get their trash filled up). If you decide to use any third-party applications (e.g., [SyncThing](https://syncthing.net/)) which create their own files/directories inside the vault, please inform the other contributors and edit the `.gitignore` file to ensure those temporary files do not get pushed to this repository. 

Lastly, the `.obsidian` directory also holds your plugin (core and community) settings. If you install any plugins that may be required to view/edit notes (e.g., the Excalidraw plugin), please inform the other contributors and edit the `Requirements` section of this `README`.  

# Guidelines
 Below are the standards and guidelines that must be followed when creating and pushing new notes to this repository. 
 1) Try to `git push` complete notes (at a minimum, notes in this repository should be ready to be shared to others, and should be easy to look back upon).
	 1) Under the project's `Extras` directory, there are `Good Examples` and `Bad Examples` directories. Please refer to the examples there as general guidelines.
2) Only push (your own, hand-typed) Lecture notes into this repository. Do NOT push assignment/lab solutions, answers, and any derivatives as those are considered to be violations of academic integrity. 
	1) Even if the instructor shares code/tips/etc., for the entire class to help with a lab/assignment, do NOT push that to this repository.
	2) Do NOT push lecture notes/slides straight from the instructor to this repository. Those notes/slides are under the instructor's copyright and we do not have permission to paste them here. You will get more out of taking notes if you re-write them in your own words.
3) All file names must be in in Pascal Snake Case (snake case, but capitalize the first letter of each word) like `Python_Iterables.md`, `C_Pointers.md`, or `Java_Abstract_Data_Type.md`. Notice that the very first word is the primary tag used in the note.
4) Each note should include at least one tag. Note tags help with the organizing of all the notes in this repository. 
	1) For example, `COMP2522 - Object Oriented Programming 1` course will teach in `Java`. The primary tag of all the notes under that course should be `Java` as it's the main encompassing subject.
5) Each note should be atomic; Do not bundle an entire 2-hour lecture into a single note, as was done under the "Bad_Examples" notes (["bad" example here](Extras/Bad_Examples/COMP1537_Week_9_Lecture.md)).  
	1) Continuing 4.1 above, `COMP2522` teaches Abstract Data Types (ADT); this could be its own note called `Java_Abstract_Data_Type.md` (or atomize it into further, smaller notes that are linked to/from this note).
	2) Every topic inside each note should include proper headings, as was done under the "Good_Examples" notes. If the heading/topic feels unrelated to the rest of the note, consider breaking that heading up into a separate note.
6) All notes must be linked. You should be able to access every note by clicking through the linked notes. Try to mimic wiki pages.
	1) The linking of notes is just for organization purposes, ensuring that each note is easily accessible; In practice, people would likely search or navigate through the directories to select whatever they need, bypassing all the clicks needed to reach a certain note. 
7) Images should be kept at a minimum (concerns regarding file sizes). 
	1) If you plan to insert a flow chart, graph, or diagram, consider looking into [mermaid.js](https://mermaid.js.org/intro/) diagrams and charts. This allows you to create diagrams through pure markdown, and if the diagram needs to be changed in the future, it can be done easily without needing the original image.
	2) If you'd like to insert an image with your own annotations or a drawing you created yourself, please create a blank Excalidraw drawing for the note (each note will have one drawing that holds any number of photos, pdfs, etc.). This method allows future editors to come back and make any changes to the drawing. Steps:
		1) First, paste the image(s) into a blank Excalidraw drawing that mimics the name of the note (e.g., for `C_Pointers.md`, create a `C_Pointers_drawing.md`)
		2) Then, create all your annotations inside that drawing and create a `frame` around the object you want to insert into your notes. If needed, create multiple `frame`s (in the same Excalidraw drawing file) if you want to insert multiple images into your notes.
		3) Lastly, link the `frame`(s) inside your note.
	3) For any other images (e.g., screenshots with no annotations) simply paste the image in the note. 
		1) Ensure the image is saved inside the `Images` directory (under `Extras`). This is simply for organization purposes. 
## Special Considerations within Notes
1) Math equations: Ideally use LaTeX as it looks the cleanest (see [this note](Extras/Bad_Examples/COMP1113_Week_1_Lecture.md) as an example). 
	1) However, this is extremely time-consuming. Acceptable alternative is to create (legible) hand-written math notes through an Excalidraw drawing. 
2) Code Snippets: Group all code inside code snippets. Also include the language you use (as done here under this "Good_Examples" note), so people's Obsidian theme can color-code things.

# AI Use
Please minimize AI use (ideally, avoid it entirely) when writing notes. Likely, you'll have an easier time remembering the notes you've written (rather than the notes you read off AI). 
There are some acceptable examples of AI use, but only after you fully review it (REQUIRES DISCUSSION - bring this up if any below are an issue for you):
1) Hand-writing your notes, then uploading a picture of your hand-written notes into AI (e.g., Claude) to convert into markdown. You've already spent the time to write your notes and (assuming AI doesn't re-word/re-write most of your notes) re-typing it into markdown will likely provide minimal gains - you could've spent your time on other courses/etc.
	1) There are plugins that can streamline this process for you; I have not used any and cannot verify their effectiveness nor safety. 
2) Uploading a picture of math formulas, graphs, diagrams, etc., into AI (e.g., Claude) then asking to provide you with the LaTeX/Mermaid formulas/code. You miss out on developing these skills if you're too reliant on AI but it can save you time.