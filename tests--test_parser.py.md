# File: `tests/test_parser.py`

## Overview
This file contains unit tests for the `CodeParser` class from the `autodoc.parser` module. The tests verify the functionality of the parser across different programming languages: Python, JavaScript, and C. Each test function creates a temporary file with sample code, parses it using the `CodeParser`, and asserts the correctness of the parsed metadata.

## Classes & Types
### Class `CodeParser`
- **Role**: The `CodeParser` class is responsible for parsing code files and extracting metadata such as language, imports, and symbols.
- **Constructors**: 
  - `__init__()`: Initializes the parser.
- **Properties**: None
- **Methods**:
  - `parse_file(file_path: Path, file_name: str, language: str) -> ParseResult`: Parses the specified file and returns metadata.

## Functions
### Function `test_parse_python((tmp_path: Path))`
- **Parameters**:
  - `tmp_path: Path`: A temporary directory path provided by the test framework.
- **Return Value**: None
- **Behavior**: 
  - Creates a temporary Python file with sample code.
  - Parses the file using `CodeParser`.
  - Asserts that the parsed metadata includes the correct language, imports, and symbols.

### Function `test_parse_javascript((tmp_path: Path))`
- **Parameters**:
  - `tmp_path: Path`: A temporary directory path provided by the test framework.
- **Return Value**: None
- **Behavior**: 
  - Creates a temporary JavaScript file with sample code.
  - Parses the file using `CodeParser`.
  - Asserts that the parsed metadata includes the correct language, imports, and symbols.

### Function `test_parse_c((tmp_path: Path))`
- **Parameters**:
  - `tmp_path: Path`: A temporary directory path provided by the test framework.
- **Return Value**: None
- **Behavior**: 
  - Creates a temporary C file with sample code.
  - Parses the file using `CodeParser`.
  - Asserts that the parsed metadata includes the correct language, imports, and symbols.

## Dependencies & Integration
The tests rely on the `CodeParser` class from the `autodoc.parser` module. The `CodeParser` is expected to correctly parse code files and extract relevant metadata, which is then verified in the test assertions.

## Examples & Notes
Each test function demonstrates how to use the `CodeParser` to parse code files and verify the correctness of the parsed metadata. The tests cover different programming languages and ensure that the parser handles various constructs such as imports, classes, and functions correctly.