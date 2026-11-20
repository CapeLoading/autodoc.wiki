# File: `tests/test_wiki.py`

## Overview
This file contains unit tests for the `WikiWriter` class in the `autodoc.wiki` module. The tests verify the functionality of generating GitHub Wiki pages, including slug formatting and cross-linking between pages.

## Classes & Types
### WikiWriter
- **Role**: The `WikiWriter` class is responsible for generating GitHub Wiki pages from documentation and dependency graphs.
- **Constructors**: 
  - `__init__(self)`: Initializes a new instance of the `WikiWriter` class.
- **Properties**: None
- **Methods**:
  - `_path_to_wiki_slug(self, path: str) -> str`: Converts a file path to a Wiki slug.
    - **Parameters**:
      - `path` (str): The file path to convert.
    - **Return Type**: str
    - **Exceptions**: None

## Functions
### test_wiki_slug_formatting
- **Parameters**: None
- **Return Type**: None
- **Behavior**: Tests the `_path_to_wiki_slug` method to ensure it correctly formats file paths into Wiki slugs.

### test_wiki_writer_creates_structure
- **Parameters**:
  - `tmp_path` (Path): A temporary directory for output files.
- **Return Type**: None
- **Behavior**: Tests the `write_wiki` method to ensure it correctly generates the structure of GitHub Wiki pages, including the home page, sidebar, footer, and cross-links between pages.

## Dependencies & Integration
- **Dependencies**: The tests rely on the `DiGraph` class from the `autodoc.graph` module to represent dependency graphs.
- **Integration**: The `WikiWriter` class is tested by creating a mock dependency graph and documentation dictionary, and then verifying that the output files are correctly generated with the expected content.

## Examples & Notes
- The `test_wiki_writer_creates_structure` function demonstrates how to use the `WikiWriter` class to generate a structured set of GitHub Wiki pages.
- Key architectural patterns include the use of a dependency graph to manage relationships between documentation files and the generation of cross-links between pages.