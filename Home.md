# Text Loom's Network Flow TUI

A terminal user interface for creating and managing node networks with parameter controls and global variables.

## Core Components
- [Node Network](#node-network) - Create, manage, and connect nodes
- [Parameters](#parameters) - Configure node properties
- [Globals](#globals) - Manage global variables
- [Status Indicators](#status-indicators) - Node state visualization
- [File Management](#file-management) - Save and load networks

## Node Network

### Navigation
- Use ↑/↓ to move between nodes
- Press Enter to select a node
- Press Space to expand/collapse node (future functionality)

### Node Management
- Press 'a' to add a new node
- Press 'd' to delete selected node
- Press 'r' to rename selected node
- Press 'm' to change node path location
- Press 'p' to view node parameters in [Parameters Window](#parameters)

### Connections
The system supports two types of connection modes:
- Input Connection ('i'): Sets the selected node as input receiver. After pressing 'i', select another node to receive its output.
- Output Connection ('o'): Sets the selected node as output provider. After pressing 'o', select another node to send output to.

Press 'x' to delete a connection. After pressing 'x', select the source node of the connection to remove.

### Node States
Press shift-c to cook (evaluate) a node. Node states are indicated by symbols:
- ◆ Cooked - Node has been evaluated
- ◇ Cooking - Node is currently evaluating
- ▪ Uncooked - Node needs evaluation
- ▫ Unchanged - Node state hasn't changed

### Global Controls
- ctrl+s: Quick save current network
- ctrl+d: Save network as
- ctrl+o: Open saved network
- ctrl+z: Undo last action
- ctrl+y: Redo last undone action
- ctrl+w: Clear entire network
- ctrl+l: Load different theme
- ctrl+q: Quit application

## Parameters

The parameter window displays and manages properties for selected nodes.

### Navigation
- j/k: Move between parameters
- Enter: Begin editing selected parameter
- Esc: Cancel parameter edit
- Tab: Move to next input field

### Management
- ctrl+x: Remove current parameter set from view
- ctrl+f: Clear all parameter sets from view

## Globals

The globals window manages system-wide variables.

### Navigation
- j/k: Move between global variables
- Enter: Edit selected global value

### Commands
- Input format: KEY:VALUE
- cut <KEY>: Delete specific global variable
- cut all globals: Delete all global variables
- Press 'n' to create new global variable

## File Management

### Navigation
- j/k: Browse files
- Enter: Select file
- q: Return to previous mode

### Operations
- s: Save file
- S: Save file as
- ctrl+o: Open file
- ctrl+s: Quick save
- ctrl+d: Save as

## Mode Switching
- Ctrl+n: Node network mode
- Ctrl+p: Parameter mode
- Ctrl+g: Global mode
- Ctrl+f: File mode
- Ctrl+h: Help mode
- Ctrl+k: Keymap mode

See also: [Full Keybinding Reference](help.md)