# File: `tests/test_scanner.py`

## Overview
This file contains unit tests for the `Scanner` class in the `autodoc.scanner` module. The `Scanner` class is responsible for scanning a project directory for source files and detecting their programming languages. The tests in this file verify that the `Scanner` correctly identifies supported file types, handles custom exclusion patterns, and enforces file size limits.

## Classes & Types
### Class: `Scanner`
- **Role**: The `Scanner` class is used to scan a project directory for source files and detect their programming languages.
- **Constructors**:
  - `__init__(project_root: Path, exclude_patterns: List[str] = [], max_file_size: int = 1024)`: Initializes a new instance of the `Scanner` class with the specified project root, exclusion patterns, and maximum file size.
- **Properties**:
  - `project_root`: The root directory of the project to be scanned.
  - `exclude_patterns`: A list of file patterns to exclude from the scan.
  - `max_file_size`: The maximum file size (in bytes) that will be scanned.
- **Methods**:
  - `scan() -> List[SourceFile]`: Scans the project directory and returns a list of `SourceFile` objects representing the detected source files.

### Class: `SourceFile`
- **Role**: Represents a source file detected by the `Scanner`.
- **Properties**:
  - `relative_path`: The relative path of the file within the project.
  - `language`: The programming language detected for the file.

## Functions
### Function: `test_scanner_finds_supported_files((tmp_path: Path))`
- **Parameters**:
  - `tmp_path`: A temporary directory provided by the test framework.
- **Behavior**: This test verifies that the `Scanner` correctly identifies supported file types (Python, JavaScript, TypeScript) and excludes unsupported files (binary files, node_modules).
- **Assertions**:
  - Asserts that supported files (`main.py`, `app.js`, `utils.ts`) are included in the scan results.
  - Asserts that unsupported files (`ignore.bin`, `node_modules/dep.js`) are excluded from the scan results.

### Function: `test_scanner_custom_excludes((tmp_path: Path))`
- **Parameters**:
  - `tmp_path`: A temporary directory provided by the test framework.
- **Behavior**: This test verifies that the `Scanner` correctly handles custom exclusion patterns.
- **Assertions**:
  - Asserts that files matching the exclusion pattern (`test.py`) are excluded from the scan results.
  - Asserts that files not matching the exclusion pattern (`src/code.py`) are included in the scan results.

### Function: `test_scanner_file_size_limit((tmp_path: Path))`
- **Parameters**:
  - `tmp_path`: A temporary directory provided by the test framework.
- **Behavior**: This test verifies that the `Scanner` enforces file size limits.
- **Assertions**:
  - Asserts that files larger than the specified size limit (`large.py`) are excluded from the scan results.

## Dependencies & Integration
The `Scanner` class and its associated tests depend on the `autodoc.scanner` module, which provides the core functionality for scanning and detecting source files. The tests use the `pytest` framework for running the tests and managing temporary directories.

## Examples & Notes
### Example Usage
```python
# Create a temporary directory for testing
with tempfile.TemporaryDirectory() as tmp_path:
    # Create some test files
    (Path(tmp_path) / "main.py").write_text("print('hello')")
    (Path(tmp_path) / "app.js").write_text("console.log('hi');")
    
    # Initialize the Scanner
    scanner = Scanner(project_root=Path(tmp_path))
    
    # Scan the project
    files = scanner.scan()
    
    # Print the relative paths of the detected files
    for file in files:
        print(file.relative_path)
```

### Notes
- The `Scanner` class uses a simple heuristic to detect the programming language of a file based on its file extension.
- The tests ensure that the `Scanner` handles various edge cases, such as large files and custom exclusion patterns.
- The `SourceFile` class is used to represent the detected source files, providing a structured way to access the relative path and language of each file.