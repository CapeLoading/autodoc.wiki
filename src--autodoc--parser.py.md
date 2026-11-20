# CodeParser.py

## Overview

`CodeParser.py` is a Python module designed to parse source code files and extract metadata about classes, functions, and other symbols. It uses Tree-Sitter for parsing when available, falling back to regex-based extraction for unsupported languages. The module provides a structured representation of the code's structure and content.

## Classes

### Class `Symbol`

**Description:**
Represents a symbol (class, function, method) in the source code.

**Attributes:**
- `name`: The name of the symbol.
- `kind`: The type of the symbol (e.g., "class", "function", "method").
- `start_line`: The starting line number of the symbol.
- `end_line`: The ending line number of the symbol.
- `docstring`: The docstring associated with the symbol.
- `parameters`: The parameters of the symbol (for functions and methods).

### Class `FileMetadata`

**Description:**
Represents metadata about a file, including its path, language, imports, and symbols.

**Attributes:**
- `path`: The relative path of the file.
- `language`: The programming language of the file.
- `imports`: A list of import statements in the file.
- `symbols`: A list of `Symbol` objects representing the symbols in the file.
- `source_code`: The raw source code of the file.
- `line_count`: The total number of lines in the file.

### Class `CodeParser`

**Description:**
The main class for parsing source code files and extracting metadata.

**Methods:**
- `parse_file(self, file_path: Path, relative_path: str, language: str)`: Parses a source code file and returns a `FileMetadata` object.
- `_run_query(self, ts_language, query_str: str, root_node)`: Runs a Tree-Sitter query on the given root node.
- `_extract_imports(self, root_node, language: str, source_bytes: bytes, ts_language=None)`: Extracts import statements from the source code.
- `_extract_symbols(self, root_node, language: str, source_bytes: bytes, ts_language=None)`: Extracts symbols from the source code using Tree-Sitter or a fallback method.
- `_extract_fallback_metadata(self, source_code: str, language: str, relative_path: str, line_count: int)`: Extracts metadata using a regex-based fallback method.
- `_extract_node_text(self, node, source_bytes: bytes)`: Extracts the text of a node from the source code.
- `_guess_name(self, node, source_bytes: bytes)`: Attempts to guess the name of a node based on its children.

## Usage

To use the `CodeParser` class, create an instance of it and call the `parse_file` method with the path to the source code file, its relative path, and the programming language.

```python
from pathlib import Path
from code_parser import CodeParser

parser = CodeParser()
file_path = Path("path/to/source_code.py")
relative_path = "source_code.py"
language = "python"

metadata = parser.parse_file(file_path, relative_path, language)
print(metadata.symbols)
```

This will output a list of `Symbol` objects representing the symbols in the source code file.