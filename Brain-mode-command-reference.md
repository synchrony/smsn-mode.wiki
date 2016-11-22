# Graph views

Brain-mode presents a graph of atoms using tree-like partial views.  A number of commands exist for changing the type and parameters of a view: forward or backward with respect to the direction of parent-child relationships, shallow or deep, and public or private.

### Change height of view (C-c C-d [n])

This command consumes a number from 1 to 7 (or one of the digits [asdf], representing 1-4) and sets the maximum depth of the view; a depth of 1 includes only the children of the current root atom, whereas a depth of 2 also includes grandchildren, and so on.

To expand the following view to two levels:
```
+ my big list of things
+ my other big list of things
```
Type "C-c C-d 2":
```
+ my big list of things
  * thing 1
  * thing 2
+ my not-quite-so-big list of things
  * thing 3
```

### Set minimum sharability (C-c C-s C-m [n])

Views may be restricted to various levels of `@sharability` according to a buffer-local minimum.  For example, private (0.25) atoms will not be shown in a buffer with a minimum `@sharability` of 0.5 (personal).  Use this command to redefine the minimum sharability, typing [0-4] or [zasdf] for 0.0 through 1.0 after the prompt.

### Set default sharability (C-c C-s C-d [n])

Normally, the default `@sharability` for the view -- i.e. the `@sharability` of new atoms created in the view -- is set to the `@sharability` of the root of the view.  Use this command to set a new default, typing [1-4] or [asdf] for 0.25 through 1.0 after the prompt.

### Switch to forward view (C-c C-v f)

Views in Brain-mode are "forward" by default: the children of an atom in the tree view are its children in the graph.  This command switches back to the default view.

### Switch to backward view (C-c C-v b)

A "backward" view shows an atom's parents beneath the atom in the tree view, grandparents beneath those, and so on.  This command switches to a "backward" view from a forward view.

### Toggle inference view style (C-c C-v i)

Switches between the default view style and the inference view style.  The latter is only meaningful if class inference is enabled.

### Switch to read-only view (C-c C-v r)

Brain-mode view buffers are editable by default.  This command allows you to protect a buffer by making it read-only.

### Switch to read-write view (C-c C-v e)

This command allows you to make the current view buffer editable (the default setting).

### Toggle properties visible (C-c C-v p)

Normally, atom properties are seen only as colors and fonts.  This command makes editable properties explicit, appending annotations beneath each atom.  For example:
```
+ Arthur Dent
    @sharability 1
    @weight      0.75
    @alias       http://dbpedia.org/resource/Arthur_Dent
```
These annotations can be modified and pushed back into the graph to update the atom's properties.

### Toggle line wrap (C-c C-v)

A convenience function to soft-wrap long lines in views.

# Navigation and search

### Visit alias in browser (C-c C-t C-a b)

The `@alias` property is commonly used to link an atom with a Web page.  Use this command to visit the page associated with the atom in your system's default Web browser.  For example, you can create an atom for the GNU home page using the `@alias` annotation:
```
* The GNU Operating System and the Free Software Movement (web page)
                @alias https://www.gnu.org/
```
After you push the view, you can visit the page by placing point on the atom and typing "C-c C-t C-a b".  See also the [Extend-o-Brain Chrome plugin](https://github.com/joshsh/smsn/tree/master/smsn-chrome-plugin), which creates bookmarks for use in Brain-mode.

### Visit URL in browser (C-c C-t a)

If the value of an atom is a raw URL (as opposed to an atom with a URL as its `@alias`), this command lets you visit that URL in your system's default browser.

### Free-text search (C-c s)

One of the simplest way to find atoms is by searching on their values.  Exend-o-Brain inherits Neo4j's Lucene query syntax, a reference of which can be found [here](http://lucene.apache.org/core/3_5_0/queryparsersyntax.html).  For example, to find atoms which mention Albert Einstein, type "Albert Einstein" at the prompt.  To find people whose name begins with Albert, type "Albert*".  A list of search results, ordered by a combination of relevance and atom `@weight`, is provided in a new buffer.

### Search external services (C-c C-t C-b [aedgmstwy])

Sometimes it is expedient to search on the text of an atom in an external service such as Google or Wikipedia.  This command provides access to a small set of commonly-used search services including Amazon, eBay, Delicious, Google, Google Maps, Google Scholar, Twitter, Wikipedia, and YouTube.  To search Google using the atom "books by Douglas Adams", for example, type "C-c C-t C-b g" with point at the atom's line in Emacs.

# Editing

## Setting properties

The four properties which influence an atom's appearance (color, weight, and font style) in a Brain-mode view are `@weight`, `@sharability`, `@priority`, `@alias`.  All but the last of these can be set on the atom at point with the following shortcuts.

### Set an atom's weight (C-c C-t C-w [n])

Atoms with higher `@weight` appear darker in views, and are ranked higher in search results.  At the prompt, type [1-4] or [asdf] for a weight of 0.25 through 1.0.  Atoms cannot have a weight of 0.0.

### Set an atom's sharability (C-c C-t C-s [n])

Atoms are colored according to `@sharability`: red for private (0.25), amber for personal (0.5), green for public (0.75), and blue for universal (1.0).  Atoms may be included or included in a view on the basis of their `@sharability`.  At the prompt, type [1-4] or [asdf] for a weight of 0.25 through 1.0.  Atoms cannot have a sharability of 0.0.

### Set an atom's priority C-c C-t C-p [n])

Atoms with nonzero `@priority` are underlined in views, with a stronger underline for higher priority levels.  At the prompt, type [0-4] or [zasdf] for a priority of 0.0 through 1.0.  Choosing a priority of 0.0 removes the `@priority` attribute altogether, as 0.0 is the default.

## Inserting properties

These commands insert a property annotation into the current buffer, after the line at point.  When the resulting view is pushed, the atom on that line is updated accordingly.  While this has the same effect as a set-property command, it gives you the option of copy-and-pasting the annotation to update many atoms at once.

### Insert weight (C-c C-a C-w [n])

This command prompts for a weight value ([1-4] or [asdf] for 0.25 through 1.0) and appends a corresponding property annotation to set the weight of an atom.

For example, typing "C-c C-a C-w 3" results in an annotation like:
```
* my big list of things
    @weight 0.75
```

### Insert sharability (C-c C-a C-s [n])

This command prompts for a sharability value ([1-4] or [asdf] for 0.25 through 1.0) and appends a corresponding property annotation to set the sharability of an atom.

For example, typing "C-c C-a C-s 1" results in an annotation like:
```
* my big list of things
    @sharability 0.25
```

### Insert priority (C-c C-a C-p [n])

This command prompts for a priority value ([0-4] or [zasdf] for 0.0 through 1.0) and appends a corresponding property annotation to set the priority of an atom.

For example, typing "C-c C-a C-s 2" results in an annotation like:
```
* my big list of things
    @priority 0.5
```

# Graph I/O

## Importing data

Extend-o-Brain data normally resides in a [Neo4j](https://neo4j.com/) graph database, and gradually changes over time as you interact with it through Brain-mode.  For bulk import of data, the following commands are provided.

### Import GraphML (C-c C-r g)

This command will import to the current graph a knowledge previously exported in the GraphML format (see below).  Normally, you will only import one GraphML file into a fresh graph.

### Import Freeplane XML (C-c C-r f)

For those migrating to Brain-mode from Freeplane, this command is your friend.  You may specify a single file, or a directory of files to import.  These are translated to the Extend-o-Brain data model and added to the current graph.

## Exporting data

Several commands are available for exporting your knowledge base -- or slices of your knowledge base -- in various formats.

### Export GraphML (C-c C-w g)

An Extend-o-Brain knowledge base is a TinkerPop-compatible property graph which can be exported in the [GraphML](http://graphml.graphdrawing.org/) format.  This can be used as a way to save and back up your data, or import it into another application.

You can export either your entire graph or a more public slice of your graph by first setting the minimum `@sharability` of your buffer.  You can tell which atoms will be exported based on the color of the file name prompt that will appear.  For example, if the prompt is red, all atoms and their relationships will be exported.  If the prompt is amber, private information (i.e. with a `@sharability` of 0.25 or less) will be excluded from the exported graph, and so on.

### Export edges (C-c C-w e)

This command creates a tab-separated file listing all abstract edges in the knowledge base, where an edge is a parent-child relationship.  This is an adjacency list in which sibling order is preserved.

### Export vertices (C-c C-w v)

This command creates a tab-separated file listing all atom vertices in the graph, along with a selection of their properties and other metadata (`@created`, `@__id`, `@weight`, `@sharability, classification and in/out scores, `@value`, and `@alias`).

### Export RDF (C-c C-w r)

Extend-o-Brain contains an experimental class inference system which is normally turned off to save CPU cycles.  If you enable it, and you understand its features and limitations, you can export an RDF dump of your knowledge base in controlled vocabularies including FOAF, DC Terms, and others.

### Export LaTeX (C-c C-w l)

A special feature for those in academia.  Write your PhD thesis in Brain-mode and export it in LaTeX!  It has been done.

# Miscellaneous commands

### Find isolated atoms (C-c C-I f)

This command finds all atoms with no connections to other atoms, displaying them in a buffer.

### Remove isolated atoms (C-c C-I r)

This command removes from the graph all atoms with no connections to other atoms, i.e. all atoms retrieved with "find isolated atoms" (C-c C-I f).

### Insert current date (C-c C-a d)

This command inserts the current local date in a yyyy-MM-dd format, e.g.
```
2016-11-22
```

### Insert time (C-c C-a t)

This command inserts the current local time in a hh:mm format, e.g.
```
10:35
```

### Insert current time, with seconds (C-c C-a s)

This command inserts the current local time in a hh:mm:ss format, e.g.
```
10:35:23
```

### Copy atom's value to clipboard (C-c C-t c)

This command copies the value of an atom to the system clipboard (as opposed to the Emacs kill ring).

### Copy atom reference to clipboard (C-c r)

This command will copy a reference for the atom at point to the system clipboard (e.g. "* :SBZFumn:").  This reference can be pasted into another view.

### Get atom info (C-c C-t i)

This command displays a selection of properties of the atom at point.

### View formula in LaTeX (C-c C-t l)

If the value of the atom at point is a LaTeX math expression (e.g. $frac{2}{3}$), this command will render and display it.


    · :kFmgECW: C-c C-v s -- toggle Emacspeak between "quiet" and "talkative"
    · :tLZUWKR: C-c C-v t -- set value truncation length
    · :I_jzFds: C-c C-w C-d [n] -- set default weight
    · :E1Nq-Nc: C-c C-w C-m [n] -- set minimum weight
    · :73P0KAX: C-c a -- acronym search
    · :lUO1IMM: C-c b -- visit URL at point
    · :fks754s: C-c d -- find duplicates
    · :dMglV74: C-c f -- find roots
    · :l-eu7j8: C-c h -- history view
    · :H_kwLRd: C-c i -- infer types
    · :NDHQa8E: C-c o -- shortcut search
    · :D4KYPf3: C-c P -- get a list of priorities
    · :kBzupOY: C-c p -- push a view
    · :yPrGUxI: C-c r -- execute Ripple query
    · :h1Re1D3: C-c s -- keyword search
    · :pJxWEmG: C-c t -- open target view
    · :tWn13Fe: C-c u -- update view
    · :fJT9D5P: C-c v -- Extendo events view
+ :xTmRA5N: Bash script to check for Brain-mode methods which don't need to start with "brain-"
    · :tEoibX9: {{{
FILE=/Users/josh/projects/fortytwo/smsn/brain/src/main/lisp/brain-mode.el

cat $FILE | grep "define-key brain-mode-map"|sed 's/.*")//'|sed 's/;;.*//'|sed 's/).*//'|tr '\t' ' ' | sed 's/^ *//'|sed 's/^.//'|sed 's/ .*//' | sed 's/-prompt//' | sort -u > /tmp/map.txt
cat $FILE | grep "defun brain" | sed 's/.*defun *//' | sed 's/ .*//' | sed 's/-prompt//' | sort -u > /tmp/all.txt

diff /tmp/all.txt /tmp/map.txt
}}}
