# Merge Node

A node that combines multiple input string lists into a single output list. Can combine inputs with optional formatting and indexing features.

## Parameters

### `single_string` (bool)
When True, merges all input strings into a single-item list.

### `insert_string` (str)
String to insert before each list item. Use 'N' as a placeholder for the item's index number (starting at 1). Automatically wrapped with newline characters.

### `use_insert` (bool)
When True, adds the `insert_string` before each item during merge.

## Features
* Accepts unlimited input connections
* Produces single output list
* Optional index-based item labeling
* Flexible input reordering
* Maintains input string formatting

## Usage Example

### Basic Merge
```text
Input 1: ["Hello", "World"]
Input 2: ["How", "Are", "You"]
Input 3: ["Today?"]

Output: ["Hello", "World", "How", "Are", "You", "Today?"]
```

### With Indexed Insertion
```text
Inputs: Same as above
insert_string: "Section N:"
use_insert: True

Output: [
    "Section 1: Hello",
    "Section 2: World",
    "Section 3: How",
    "Section 4: Are",
    "Section 5: You",
    "Section 6: Today?"
]
```

### Single String Mode
```text
Inputs: Same as above
single_string: True

Output: ["Hello World How Are You Today?"]
```