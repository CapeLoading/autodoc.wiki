# `registry.py`

## Overview
This module provides language-specific configurations, file extension mappings, and tree-sitter queries. It facilitates the integration of various programming languages and file types into a unified system, enabling features like syntax highlighting, code analysis, and more.

## Classes & Types

### `EXTENSION_MAP`
- **Role**: Maps file extensions to their corresponding tree-sitter language names.
- **Type**: `dict[str, str]`
- **Properties**:
  - `EXTENSION_MAP`: A dictionary where keys are file extensions (e.g., `.py`, `.js`) and values are tree-sitter language names (e.g., `python`, `javascript`).

### `LANGUAGE_QUERIES`
- **Role**: Contains tree-sitter query patterns for different languages to identify specific syntax elements like imports and symbols.
- **Type**: `dict[str, dict[str, str]]`
- **Properties**:
  - `LANGUAGE_QUERIES`: A dictionary where keys are language names (e.g., `python`, `javascript`) and values are another dictionary containing query patterns for different elements like `imports` and `symbols`.

## Functions

### `DEFAULT_EXCLUDES`
- **Role**: Provides a list of default file patterns to exclude from processing.
- **Parameters**: None
- **Return Type**: `list[str]`
- **Behavior**: Returns a list of file patterns that should be excluded from processing, such as directories like `node_modules`, `__pycache__`, and specific file types like `.pyc` and `.lock`.

## Dependencies & Integration

- **Tree-sitter**: This module integrates with the tree-sitter library to parse and query code syntax. The `LANGUAGE_QUERIES` dictionary provides the necessary patterns to identify specific syntax elements in different languages.
- **File Extensions**: The `EXTENSION_MAP` dictionary maps file extensions to their corresponding tree-sitter language names, enabling the system to recognize and process files of different types.

## Examples & Notes

### Usage Example
```python
from autodoc.languages.registry import EXTENSION_MAP, LANGUAGE_QUERIES

# Get the tree-sitter language name for a Python file
language_name = EXTENSION_MAP['.py']
print(language_name)  # Output: python

# Get the tree-sitter query for Python imports
python_imports_query = LANGUAGE_QUERIES['python']['imports']
print(python_imports_query)
# Output: (import_statement) @import
#         (import_from_statement) @import
```

### Key Architectural Patterns
- **Mapping and Querying**: The use of `EXTENSION_MAP` and `LANGUAGE_QUERIES` demonstrates a mapping and querying pattern, where different keys map to specific values or configurations.
- **Exclusion List**: The `DEFAULT_EXCLUDES` list provides a simple exclusion pattern, which is useful for filtering out unnecessary files or directories during processing.

This module is essential for enabling language-aware features in a unified code processing system.