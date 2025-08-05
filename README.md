# The C# Player's Guide - C# 11 Expansion


Required Members
    1. Enforce Initialization – Create a UserProfile class with required properties Username and Email.
    2. Incomplete Init Test – Try to instantiate an object without setting required members and handle the error.
    3. Deserialization Check – Simulate JSON deserialization and required fields handling.
    4. Required Property GameItem – Model a game item that must have Name and ID set.
    5. Validation Layer – Build a wrapper that checks required properties before saving object.

Raw String Literals
    1. Multiline Message – Use a raw string literal to print a poem or formatted email body.
    2. JSON Formatter – Define a raw JSON structure using """ syntax and output it.
    3. Regex Expression – Use a raw string for complex regex without escaping.
    4. HTML Builder – Write multiline HTML using raw strings and output it.
    5. Code Block Documentation – Use raw string to simulate embedding code snippets in documentation.

List Patterns
    1. Starts With Pattern – Match arrays starting with [1, 2, ..] using list patterns.
    2. Exact Match – Match [3, 5, 7] only and react accordingly.
    3. Ends With Pattern – Detect arrays ending in [.., 10].
    4. Length-Specific Pattern – Match arrays of length 4 with specific structure.
    5. Multi-Match Processor – Match different input patterns and respond with distinct messages.

Span Pattern Matching
    1. Span Reader – Use Span<char> to check if a string begins with a given substring.
    2. Efficient Parser – Use Span<byte> for fast parsing of binary data.
    3. Buffer Scanner – Scan for patterns in large Span<char> input (e.g., XML tag).
    4. Span Substring Finder – Extract middle portions using slicing and match them.
    5. Safe Span Analyzer – Implement pattern matching while preventing out-of-bounds errors.

UTF-8 String Literals
    1. Define UTF-8 Greeting – Store “Hello” in a UTF-8 byte literal and print it.
    2. Binary File Writer – Write a UTF-8 literal string to a .txt file using bytes.
    3. Encoding Comparator – Compare UTF-8 vs UTF-16 byte counts and print.
    4. Byte Display – Show raw bytes of a UTF-8 string in hex format.
    5. Cross-System Compatibility – Simulate a program that receives UTF-8 strings from another system and prints them.
