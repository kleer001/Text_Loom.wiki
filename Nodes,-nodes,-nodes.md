# Text Loom Node Reference 🧵

A comprehensive guide to Text Loom's node system for text processing and manipulation.

## Text Manipulation

### ✏️ [Text Node](https://github.com/kleer001/Text_Loom/wiki/Text-Node) 
Manipulates text strings with advanced list support and flexible formatting options.

### ✂️ [Split Node](https://github.com/kleer001/Text_Loom/wiki/Split-Node) 
Divides input based on list selection or random sampling with powerful expression support.

### 📑 [Section Node](https://github.com/kleer001/Text_Loom/wiki/Section-Node) 
Sections text based on prefix matching patterns with support for wildcards, regex, and shortcuts.

### 📝 [Make List Node](https://github.com/kleer001/Text_Loom/wiki/MakeList-Node) 
Parses numbered lists from text with support for multiple numbering formats.

### 🔗 [Merge Node](https://github.com/kleer001/Text_Loom/wiki/Merge-Node) 
Combines multiple input string lists with optional formatting and indexing.



## Core Processing Nodes

### 🤖 [Query Node](https://github.com/kleer001/Text_Loom/wiki/Query-Node) 
Interfaces with Large Language Models (LLMs) for advanced text generation and processing.

### ⚪ [Null Node](https://github.com/kleer001/Text_Loom/wiki/Null-Node) 
Simple pass-through node for routing data without modification.

### 🔄 [Looper Node](https://github.com/kleer001/Text_Loom/wiki/Looper-Node) 
Enables iterative processing with configurable loop behavior and feedback mechanisms.

## File Operations

### 📥 [File In Node](https://github.com/kleer001/Text_Loom/wiki/FileIn-Node) 
Reads and parses text files or input strings into lists with smart file monitoring.

### 📤 [File Out Node](https://github.com/kleer001/Text_Loom/wiki/FileOut-Node) 
Writes content to text files with intelligent caching and formatting options.

## Common Node Combinations

### Text Processing Pipeline
[File In Node](https://github.com/kleer001/Text_Loom/wiki/FileIn-Node) → [Section Node](https://github.com/kleer001/Text_Loom/wiki/Section-Node) → [Query Node](https://github.com/kleer001/Text_Loom/wiki/Query-Node) → [File Out Node](https://github.com/kleer001/Text_Loom/wiki/FileOut-Node)
* Read text file
* Section content by pattern
* Process with LLM
* Save results

### List Processing Chain
[Make List Node](https://github.com/kleer001/Text_Loom/wiki/MakeList-Node) → [Split Node](https://github.com/kleer001/Text_Loom/wiki/Split-Node) → [Text Node](https://github.com/kleer001/Text_Loom/wiki/Text-Node) → [Merge Node](https://github.com/kleer001/Text_Loom/wiki/Merge-Node)
* Parse numbered list
* Split into sections
* Modify text
* Recombine results

### Iterative Processing
[File In Node](https://github.com/kleer001/Text_Loom/wiki/FileIn-Node) → [Looper Node](https://github.com/kleer001/Text_Loom/wiki/Looper-Node) → [Query Node](https://github.com/kleer001/Text_Loom/wiki/Query-Node) → [File Out Node](https://github.com/kleer001/Text_Loom/wiki/FileOut-Node)
* Load content
* Process iteratively
* Generate responses
* Save results