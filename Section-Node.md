# Section Node

A specialized node that sections input text based on prefix matching patterns. Separates input text into three outputs based on two prefix patterns, with lines matching either prefix routed to corresponding outputs and unmatched lines sent to the third output.

## Parameters

### `prefix1` (str)
First prefix pattern to match.

### `prefix2` (str)
Second prefix pattern to match.

### `delimiter` (str)
Separates prefix from content. Default: ":"

### `trim_prefix` (bool)
When True, removes prefix from matched lines.

### `enabled` (bool)
Enables/disables node functionality.

## Pattern Types

### 1. Wildcard Patterns
* `*` - Matches any sequence of characters
* `?` - Matches exactly one character

#### Examples
* `"Q*"` matches "Q:", "Query", "Question"
* `"Speaker?"` matches "Speaker1", "Speaker2"
* `"*Bot"` matches "ChatBot", "TestBot"

### 2. Regex Patterns
Start with `^` and support full regex matching.

#### Example
* `"^Chapter\d+"` matches "Chapter1", "Chapter22"

### 3. Shortcut Patterns
Start with `@` and use predefined regex patterns from configuration.

#### Example
* `"@scene"` might match scene headings

## Input/Output

### Input
* List[str]: Strings to process

### Outputs
* Output[0]: Lines matching first prefix
* Output[1]: Lines matching second prefix
* Output[2]: Unmatched lines

## Usage Examples

### Simple Pattern Matching
```python
Input: ["Q: What time?", "A: 3 PM", "Note: check later"]
prefix1 = "Q*"
prefix2 = "A*"

Output[0]: ["What time?"]
Output[1]: ["3 PM"]
Output[2]: ["Note: check later"]
```

### Complex Scene Processing
```python
Input: [
    "INT. COFFEE SHOP - DAY",
    "DETECTIVE SMITH: Hello",
    "Q: First question",
    "(looking around)",
    "A: Detailed answer"
]
prefix1 = "@scene"
prefix2 = "Q*"

Output[0]: ["COFFEE SHOP - DAY"]
Output[1]: ["First question"]
Output[2]: ["DETECTIVE SMITH: Hello", "(looking around)", "A: Detailed answer"]
```

## Technical Notes
* Whitespace around prefixes and delimiters is normalized
* Empty outputs contain `[""]` rather than `[]`
* Wildcard patterns are converted to regex internally
* Delimiter within prefix is treated as part of the prefix

# Shortcut Pattern Reference

The Section Node supports the following shortcut patterns, each starting with `@`. These provide convenient matching for common text patterns.

## Script Format Patterns

### `@scene`
Matches scene headers
* Pattern: `^(INT\.|EXT\.)`
* Examples: "INT. COFFEE SHOP - DAY", "EXT. CITY STREET - NIGHT"

### `@character`
Matches character names in all caps
* Pattern: `^[A-Z][A-Z\s]+$`
* Examples: "SARAH", "DETECTIVE JONES"

### `@direction`
Matches parenthetical stage directions
* Pattern: `^\(.*\)$`
* Examples: "(laughing)", "(checks watch nervously)"

### `@transition`
Matches scene transitions
* Pattern: `^[A-Z\s]+(TO|IN|OUT):$`
* Examples: "CUT TO:", "FADE IN:", "DISSOLVE TO:"

## Transcript Patterns

### `@speaker`
Matches speaker labels with colon
* Pattern: `^[A-Za-z][A-Za-z\s]*:`
* Examples: "Speaker:", "Person A:", "Interviewer:"

### `@timestamp`
Matches timestamp formats
* Pattern: `^\[?\d{1,2}:\d{2}(:\d{2})?\]?`
* Examples: "[00:00]", "00:00:00", "[1:23]"

### `@question`
Matches question markers in transcripts
* Pattern: `^Q:`
* Examples: "Q: What happened next?"

### `@answer`
Matches answer markers in transcripts
* Pattern: `^A:`
* Examples: "A: Well, let me explain."

## Digital Format Patterns

### `@email`
Matches email addresses
* Pattern: `^[\w\.-]+@[\w\.-]+\.[a-zA-Z]{2,}$`
* Examples: "user@example.com", "name.last@domain.co.uk"

### `@handle`
Matches social media handles
* Pattern: `^@[\w\.-]+$`
* Examples: "@username", "@user.name"

### `@hashtag`
Matches hashtags
* Pattern: `^#[\w-]+$`
* Examples: "#topic", "#trending-now"

### `@ipv4`
Matches IPv4 addresses
* Pattern: `^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$`
* Examples: "192.168.0.1", "10.0.0.1"

## Date and Time Patterns

### `@date`
Matches common date formats
* Pattern: `^\d{4}-\d{2}-\d{2}|\d{1,2}/\d{1,2}/\d{2,4}$`
* Examples: "2024-01-20", "01/20/2024", "1/20/24"

### `@time`
Matches time formats
* Pattern: `^\d{1,2}:\d{2}(:\d{2})?\s*(am|pm)?$`
* Examples: "13:45", "1:45pm", "09:30:00"

## Other Common Patterns

### `@phone`
Matches phone numbers
* Pattern: `^\+?\d{1,3}[-\.]?\s*\(?\d{3}\)?[-\.]?\s*\d{3}[-\.]?\s*\d{4}$`
* Examples: "+1-555-123-4567", "(555) 123-4567", "5551234567"

### `@currency`
Matches currency amounts
* Pattern: `^[$€¥£]\s*\d+(\.\d{2})?$`
* Examples: "$100.00", "€50", "¥1000"