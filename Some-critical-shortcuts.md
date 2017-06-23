
(Note to authors: Edit this document not in the wiki, but rather in the graph, at :JwGnhoHw23PfCIyp:.)

# Reading the screen

Most of the time, probably, you will be "visiting" a note in the "forward view". To do this is to view its `title` in the title bar and its `content`, which consists of other notes, in the buffer.

Each line of the buffer lists a note's title. The two numbers on the right count "backward branches" (the number of notes to which that note belongs) and "forward branches" (the number which belong to it). A backward branch count is highlighted in yellow if greater than 1. Notes with markdown content carry a purple flag. Notes with markdown content and forward-branches carry a red flag.

The backward view is similar, but rather than listing notes belonging to the visited note, the buffer lists notes to which the visited note belongs.

# Adding notes

## `C-c n`: Create and visit a new note.

It will be (initially) titled "life, the universe, and everything". "Visiting" it means viewing a buffer containing the (currently empty, because it was just created) list of notes that it links to.

## Ordinary typing: Create a new note, linked to from the currently visited node.

The note must begin with a single non-whitespace character, followed by whitespace. Tab indentation can be used to make it a member of a later generation; with no leading whitespace, it is a member of the first generation.

This can only be done from the forward view.

# Edit-submode shortcuts

## `C-c s`: Search for text.

The search uses Lucene syntax. Examples of valid searches include `cat`, `cat*` (words that start with "cat"), `cats OR dogs`, `cats AND dogs`, `(cats OR dogs) AND "ironic contemplation"`, ...

## `C-c p`: Push to the graph from the view

You could reasonably call this "save".

## `C-c u`: Pull from the graph to the view ("update|refresh view")

## `C-c h`: View this session's history of notes visited

## `C-c m`: Toggle between edit-submode and move-submode.

When you switch to move-submode, a message says so in the minibuffer, and the cursor becomes green. (Unless you're using smsn in the emacs-smsn docker bundle, in which case the cursor cannot change color.)

# Move-submode shortcuts

These commands are only available from move-submode. They are also the only commands that don't start with `C-something`.

## `u`: undo

## `f`: forward-view

## `b`: backward-view

## `h [height]`: set view height

`height` can be a number from 1 to 7.

## `t`: visit note at cursor, leaving current buffer open

## `n`: visit note at cursor, closing current buffer

## `z`,`x`,`c`,`v`: highlight, cut, copy, paste

Remember, to copy the note and not just its text, include the bullet.

## `i`,`j`,`k`,`l` = up, left, down, right

For speed, these shortcuts free you from having to move your hand between the letters and the arrow keys.

## `o`: open the note "at point" (under cursor) in another window.

Buffer-list-mode uses the same shortcut to open the file at point in another window.

## `O`: move cursor to the other window, if there is one

## `p [value-shortcut]`: set priority

The default priority is 0.

Nonzero priority causes some amount of underlining and leads to a higher position in text search results.

## `w [value-shortcut]`: set weight

The default weight is 0.5.

High weight causes some amount of bold font and leads to a higher position in text search results. Low weight has the reverse effect.

## `s [value-shortcut]`: set source

Todo: Document.

# Frame, buffer or window shortcuts (built into Emacs)

Emacs "frames" contain Emacs "windows", which display Emacs "buffers". "What everyone else in the world calls [windows are called “frames” by emacs](https://blasphemousbits.wordpress.com/2007/05/04/learning-emacs-part-4-buffers-windows-and-frames/)."

## `C-x b`: Show another buffer in this window. The user is prompted for the name of the other window. Tab-completion (even from the middle of words) is available.

## `C-x C-b`: Open the buffer list.

## `C-x o`: Move cursor to another window in this frame

## `C-x 2`: Split this window into two windows, horizontally

## `C-x 3`: Split this window into two windows, vertically

## `C-x 1`: Close the other windows in this frame

## `C-x 5 2`: Create another frame
