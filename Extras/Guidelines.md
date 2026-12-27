Note, the guidelines listed below are a work-in-progress. These will NOT be enforced until Term 3, once contributors have further refined their note-taking skills and can comfortably follow a proper standard.

In the meantime, just try to make any new notes somewhat match the existing notes under `/Term_2`.

Below are the standards and guidelines that must be followed when creating and pushing new notes to this repository. 
 1) Try to `git push` complete notes (at a minimum, notes in this repository should be ready to be shared to others, and should be easy to look back upon).
	 1) Under the project's `Extras` directory, there are `Good Examples` and `Bad Examples` directories. Please refer to the examples there as general guidelines.
	 2) You can forgo reading the rest of the text below, if you just take a look inside the `Good Examples` directory and mimic what's there.
2) Only push (your own, hand-typed) Lecture notes into this repository. Do NOT push assignment/lab solutions, answers, and any derivatives as those are considered to be violations of academic integrity. 
	1) Even if the instructor shares code/tips/etc., for the entire class to help with a lab/assignment, do NOT push that to this repository.
	2) Do NOT push lecture notes/slides straight from the instructor to this repository. Those notes/slides are under the instructor's copyright and we do not have permission to paste them here. You will get more out of taking notes if you re-write them in your own words.
3) All file names must be in in Pascal Snake Case (snake case, but capitalize the first letter of each word) like `Python_Iterables.md`, `C_Pointers.md`, or `Java_Abstract_Data_Type.md`. Notice that the very first word is the primary tag used in the note.
4) Each note should include at least one tag. Note tags help with the organizing of all the notes in this repository. 
	1) For example, `COMP2522 - Object Oriented Programming 1` course will teach in `Java`. The primary tag of all the notes under that course should be `Java` as it's the main encompassing subject.
5) Each note should be atomic; Do not bundle an entire 2-hour lecture into a single note, as was done under the "Bad_Examples" notes ([example here](Extras/Bad_Examples/COMP1537_Week_9_Lecture.md)).  
	1) Continuing 4.1 above, `COMP2522` teaches Abstract Data Types (ADT); this could be its own note called `Java_Abstract_Data_Type.md` (or atomize it into further, smaller notes that are linked to/from this note).
	2) Every topic inside each note should include proper headings, as was done under the "Good_Examples" notes. If the heading/topic feels unrelated to the rest of the note, consider breaking that heading up into a separate note.
6) All notes must be linked. You should be able to access every note by clicking through the linked notes. Try to mimic wiki pages (e.g., (Wikipedia)[https://www.wikipedia.org/])
	1) The linking of notes is just for organization purposes, ensuring that each note is easily accessible; In practice, people would likely search or navigate through the directories to select whatever they need, bypassing all the clicks needed to reach a certain note. 
	2) Report any broken links to any contributors (or fix them yourself).
7) Do not create new directories for each subject/course/etc. 
	1) All notes we create should fall under its respective term (**Up For Debate** - maybe just one "Notes folder" )
8) Images should be kept at a minimum (concerns regarding file sizes). 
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
2) Code Snippets: Group all code inside code snippets, rather than just typing it out in plaintext. Also include the language you use (as done here under this "Good_Examples" note), so people's Obsidian theme can color-code things.