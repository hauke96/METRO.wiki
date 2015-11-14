The line creation tool is actually just a dialog to create [[train lines]]. Just click on the third symbol on the toolbar to open the dialog.

The dialog contains a list of all lines and controls to change the important values of the line. While creating or changing a line, you can interact with the tracks (s. [Create a line](#create-a-line) ).

**Table of content:**

* [Create a line](#create-a-line)
* [Edit a line](#edit-a-line)
* [Remove a line](#remove-a-line)
* [Error messages](#error-messages)
* [Trivia](#trivia)

This is the dialog when you open it. On the top left corner is the icon of the toolbar:

![](http://hauke-stieler.de/public/METRO/wiki/line_creation_tool.png)

# Create a line
To create a new line, the requirement are the tracks which should be assigned to the line. After building tracks, just click on the *Create line*-button and select each [[node]] of the track. After selecting all nodes, you must choose a *name* for the line. Last but not least a Line needs a *color*. There's a default color (light blue aka metro blue) but you can also choose on a color that's **not used yet**.

# Edit a line
You can also edit lines by clicking on the *Edit line*-button :o

Now you can change everything you can change while [creating a line](create-a-line).

# Remove a line
Removing a train line is very complicated: First you have to click on a line and *then* click on the *Remove line*-button.

# Error messages
Because `METRO` needs a special format of line, there are a few error messages described in the following table:

| Message | Description |
| ------------- | ------------- |
| An erorr occured while reading data :( | The format has been saved in a wrong way (either `color` is not set or the `line` itself is missing) |
| The line `<LINE_NAME> `already exists. | really??? I added this ... nvm |
| Please enter a name! | Every line need a name, so just do what `METRO` tells you! Btw: The line is the unique identifier of the line so it has to be unique. |
| Train Line is not valid! | Interesting message with the most complicated reason of these error messages:<br><ul><li> A line has to have at least two nodes</li><li>A line must have exact two nodes with one neighbor node of the same line (meaning: has to have exactly two ends. Not one, not three, *two*)</li></ul> |
| No duplicate colors are allowed! | A color can only appear only once. |

# Trivia
The symbol of the *line creation tool* is the icon of git with an additional branch in a lighter gray.