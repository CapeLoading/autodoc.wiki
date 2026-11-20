# `src/autodoc/scanner.py`

## Overview
The `src/autodoc/scanner.py` file contains a `Scanner` class and a `SourceFile` data class. The `Scanner` class is responsible for scanning a project directory for documentable source files, filtering out excluded files, and determining the language of each file using a predefined mapping. The `SourceFile` data class represents a single source file discovered by the scanner.

## Classes & Types

### `SourceFile`
**Role**: Represents a single source file discovered by the scanner.
**Properties**:
- `path`: Absolute or resolved path of the file.
- `relative_path`: Relative path of the file to the project root.
- `language`: Language of the file, determined by its extension.

### `Scanner`
**Role**: Scans a project directory for documentable source files.
**Constructors**:
- `__init__(project_root: str | Path, exclude_patterns: list[str] | None = None, max_file_size: int = 50000, extra_languages: dict[str, str] | None = None)`: Initializes the scanner with the project root, optional exclude patterns, maximum file size, and additional language mappings.

**Properties**:
- `project_root`: Absolute path of the project root.
- `exclude_patterns`: List of glob patterns to exclude from scanning.
- `max_file_size`: Maximum file size in bytes to consider.
- `extension_map`: Mapping of file extensions to languages.

**Methods**:
- `scan() -> list[SourceFile]`: Walks the project directory and returns a list of `SourceFile` objects representing all documentable source files.
- `_is_excluded(relative_path: str) -> bool`: Checks if a relative path matches any exclude glob pattern.
- `_is_binary(path: Path) -> bool`: Heuristically checks if a file is binary by looking for null bytes.

## Functions
No standalone functions are provided in this file.

## Dependencies & Integration
The `Scanner` class depends on the `DEFAULT_EXCLUDES` and `EXTENSION_MAP` constants from the `autodoc.languages.registry` module. These constants provide default exclude patterns and language mappings, respectively, which are used by the `Scanner` class during the file scanning process.

## Examples & Notes
Here is a brief usage snippet demonstrating how to use the `Scanner` class:

```python
from autodoc.scanner import Scanner

# Create a scanner instance
scanner = Scanner(project_root="/path/to/project", exclude_patterns=["*.tmp", "*.log"])

# Scan the project directory
source_files = scanner.scan()

# Print discovered source files
for file in source_files:
    print(f"Path: {file.path}, Relative Path: {file.relative_path}, Language: {file.language}")
```

Key architectural patterns used in this module include:
- **Data Classes**: The `SourceFile` data class is used to store information about each source file in a structured manner.
- **Heuristics**: The `_is_binary` method uses a heuristic to determine if a file is binary, which is useful for filtering out non-documentable files.

Side effects:
- The `scan` method logs errors if the project root does not exist or is not a directory.
- The `scan` method logs debug information for excluded files, files exceeding the maximum size, and binary files.