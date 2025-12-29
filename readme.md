# Graph Editor

![preview image](./preview.png)

A tool I generated using Gemini 3 Pro Preview and tweaked slightly for personal use. Nodes are repulsed from each other with an intensity proportional to the inverse square of the distance, and attracted to each other with an intensity proportional to the distance. This allows the nodes to naturally organize themselves into a convenient and aesthetically pleasing shape.

# Controls

Note: these keybinds are disabled in camera and text mode to prevent undesirable interference with the mode functionality.

|Key|Function|
|-|-|
|C|Camera mode - WASD, arrow keys, or dragging to pan, and scrolling to zoom
|E|Edge mode - click and drag starting and ending at a node to create an edge, and ctrl+click to see cyan circles that when clicked toggle whether an end is directed or undirected
|N|Node mode - click to spawn a node at the cursor position
|X|Remove mode - click or drag to remove nodes and edges
|T|Text mode - click a node to open its textbox, or click a textbox to select the end of its text, and type to add text
|S|Save - save the graph's node, edge, and camera data to a local JSON file
|L|Load - load the graph's node, edge, and camera data from a local JSON file

These are not.

|Key|Function|
|-|-|
|Ctrl+Z|Undo - Undo the previous action
|Ctrl+Y|Redo - Redo the previous action