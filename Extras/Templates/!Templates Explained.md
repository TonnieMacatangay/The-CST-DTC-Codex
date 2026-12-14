---
tags:
  - obsidian
  - templates
Date Created: 2026-05-18 07:14
Date Last Edited: Monday 18th May 2026 07:14:45
---
To get the File Properties at the top of this page, just `Ctrl + P` (or whatever hotkey is used to open up command palette) and `Add file property`. 

All templates here are paired with the `Templater` community plugin, to easily use the shortcuts below. Alternatively, you can simply copy and paste the raw markdown to use yourself.

List of Templates:
```base
formulas:
  Time Last Modified: 'file.mtime.format("YYYY-MM-DD : HH:mm:ss")'
  Time Created: 'file.ctime.format("YYYY-MM-DD : HH:mm:ss")'
properties:
  file.name:
    displayName: File Name
  note.tags:
    displayName: Tags
  formula.Time Created:
    displayName: Time Created
views:
  - type: table
    name: Table
    filters:
      and:
        - file.folder == "Extras/Templates"
    order:
      - file.name
      - tags
      - formula.Time Created
      - formula.Time Last Modified
    sort:
      - property: file.name
        direction: DESC
    columnSize:
      file.name: 260
      note.tags: 277
      formula.Time Created: 220
      formula.Time Last Modified: 220

```

## Templates - New Notes
Anytime we wanna automate something, usually just go with a template.
For example: Creating a new note, use `Crtl + T` in an empty note. You'll see a list of templates. Select the `Create new Standard Note` template and it will automatically fill-in the note with most things needed.
## Templates - Within Existing Notes
Use `Ctrl + T` to open up the shortcut for templates. 
The templates below are meant to be used within a note 
(i.e., while working on a note, not when first creating a note)
You can also just copy from here and paste if needed.

### [[Spoiler Warning]]
> [!question]- Spoiler/Hidden note
> Create this using:
> \> [!question] - \<insert title here\>
> \> \<insert hidden text here\>
> Also, I've create a template for future use

### [[Tooltip]]
<abbr title="Template was created to make this go faster, or you can just 
copy and paste whatever is here. 
Do shift+enter to help format the hidden message">In case there's a difficult word or something, do this to keep a little note of what that word means, or if you want to add any additional info when you hover the cursor above the words</abbr>

### [[Superscript]]
Superscripts are cool <sup>so I made a template for it (just slightly different from this)</sup>

### [[Subscript]]
Subscripts are cool too<sub>and that has it's own template as well</sub>

### [[Highlight]]
==Highlighting text is cool too, and a template was made to help highlight a lot of text==

### [[Underline]]
<u>Underlining words could be nice, so a template was made. </u>
<u>BUT it's common convention that underlined words are links, so it could be confusing.</u>

### [Colour Text](Colour%20Text.md)
Follows <span style="color:red">HTML</span> format. When using this template, just highlight the word(s) you want to change the color of, and then a prompt will appear. Simply type in the colour you want to change the text to and hit enter.
<span style="color:red">This is red text!</span>

## Non-Templates
Not a template, but just some quick things to include here

### Strike Through
Faster to just memorize this than use Templater; select text you want to strike through then press `Shift + ~ + ~`. (press `Shift`, then press `~` twice)

~~Example of text to strike through~~

# Other Templates (No Templater Required)
### LaTeX examples:
$$
\frac{x}{y} + x_n + x^n
$$

$$
\sum_{i=1}^{n} 
i = \frac {n*(n+1)} {n+4} 
$$

$$
\int_{n}^{\infty} 
\frac {n*(n+1)} {n+4} 
$$

$$
b \geq a
$$
$$
a \gt b
$$
$$
\begin{matrix}  
1 & 2 & 3\\  
a & b & c  
\end{matrix}
$$

### Creating Links to earlier blocks of text 
(taken from Obsidian wiki: https://obsidian.md/help/links)

First, ensure we are using Markdown format in settings (instead of Wikilink formats)

Next, if we wanna link some text (i.e., a regular paragraph) then just create a new line and add a caret `^` followed immediately by a unique identifier (any alpha-numeric string, no spaces or special characters. See very first paragraph for example)

Lastly, just type `[[#^]]` and select the text with the unique identifier.
You can even edit the text afterwards so it functions like a hyperlink.
[InsertTextHere](#^exampleForLater)
[InsertTextHere](#exampleForLater) <- strictly for non-Obsidian MarkDown (i.e., won't work here in Obsidian)

### Creating Links to Other Notes/sub-headings in Other Notes 
(taken from Obsidian wiki: https://obsidian.md/help/links#Link+to+a+heading+in+a+note)

To link to a heading in another note, add a hash (`#`) at the end of the link destination, followed by the heading text.

For example, `[[About Obsidian#Links are first-class citizens]]` will create a link to [About Obsidian > Links are first-class citizens](https://obsidian.md/help/obsidian#Links%20are%20first-class%20citizens).

You can add multiple hash symbols for each subheading.

For example, `[[Help and support#Questions and advice#Report bugs and request features]]` will create a link to [Help and support > Questions and advice > Report bugs and request features](https://obsidian.md/help/resources#Questions%20and%20advice#Report%20bugs%20and%20request%20features).

### Linking Excalidraw Images into Notes
Press "`F`" to have the Frame Tool selected (or More Tools -> Frame Tool) and create a frame. Everything inside the frame will show up later in notes.

Then, right-click the frame and `Copy [[link]] for selected element(s)` then select `Area`.
You can then just paste whatever was copied to your clipboard and you can see the thing you drew in Excalidraw. Example:
![[Arduino Tutorial 3 Sketches#^frame=vSq9X6fR|1000]]
Note, you can resize this image if you add a pipe `|` near the very end of the link, followed by the size in pixels(?). Some example sizes: `|1000` or `|1000x1000`

### Multi Column within a Note
<div class="two-columns" style="--column-count: 3;">

This text is going to be formatted in 3 columns. If the --column-count parameter wasn't specified it would default to 2.

</div>

> [!NOTE] NOTE! Requirements for this:
> In a .css file for obsidian (typically found in ~/.obsidian/.snippets), ensure you have:
> ```
> .two-columns {
> column-count: var(--column-count, 2);
> }
> ```
Credit to https://www.reddit.com/r/ObsidianMD/comments/rmaviy/is_there_a_way_to_do_this_in_obsidian_split_the/#:~:text=Two%20years%20later
