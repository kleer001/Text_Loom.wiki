## Core Processing Nodes

### 🤖 Query Node
Language model integration for text generation and processing. Connects your node graph to local LLM installations for advanced text operations.
[Details](QueryNode.md)

### ⭕ Null Node
Simple pass-through node for routing data without modification.
[Details](NullNode.md)

### 🔄 Looper Node
Powerful iterative processing node supporting various loop modes and feedback operations.
[Details](LooperNode.md)

## File Operations

### 📝 File Out Node
Smart file writing with content hashing and optional formatting.
[Details](FileOutNode.md)

### 📄 File In Node
Versatile file reading with automatic change detection and list parsing.
[Details](FileInNode.md)

## Text Manipulation

### ✏️ Text Node
Advanced text string manipulation with list syntax support and flexible formatting options.
[Details](TextNode.md)

### ✂️ Split Node
Sophisticated list splitting using index selection or random sampling.
[Details](SplitNode.md)

### 📋 Section Node
Pattern-based text sectioning with support for wildcards, regex, and predefined patterns.
[Details](SectionNode.md)

### 🔀 Merge Node
Combines multiple input lists with optional formatting and indexing.
[Details](MergeNode.md)

## Quick Start Guide

1. Input: Start with `File In` or `Text` nodes to get your content into the system
2. Process: Use specialized nodes like `Split`, `Section`, or `Query` to manipulate your text
3. Loop: Add `Looper` nodes for iterative processing when needed
4. Output: Finish with `File Out` nodes to save your results

## Common Workflows

### Text Processing Pipeline
```mermaid
graph LR
    A[File In] --> B[Text]
    B --> C[Section]
    C --> D[File Out]
```

### Iterative Processing
```mermaid
graph LR
    A[File In] --> B[Looper]
    B --> C[Query]
    C --> D[Text]
    D --> E[File Out]
```

### Advanced Sorting
```mermaid
graph LR
    A[File In] --> B[Split]
    B --> C[Section]
    C --> D[Merge]
    D --> E[File Out]
```