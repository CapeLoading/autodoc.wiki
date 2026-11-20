# File: `tests/test_generator.py`

## Overview
This file contains unit tests for the `PromptBuilder` class and its associated logic for generating prompts based on file metadata and child summaries. The tests ensure that the `PromptBuilder` correctly incorporates file and child module information into the generated prompts.

## Classes & Types
### Class: `PromptBuilder`
- **Role**: This class is responsible for building prompts for files and their associated child modules.
- **Constructors**: None
- **Properties**: None
- **Methods**:
  - `build_file_prompt(meta: FileMetadata, child_summaries: Dict[str, str]) -> str`: Builds a prompt for a file based on its metadata and child summaries.

## Functions
### Function: `test_prompt_builder_includes_child_summaries()`
- **Parameters**: None
- **Return Type**: None
- **Behavior**: This function tests the `PromptBuilder` class by creating an instance and using it to build a prompt for a file with associated child summaries. It asserts that the prompt includes the file path, child module path, child module summary, and function signature.

## Dependencies & Integration
The `test_prompt_builder_includes_child_summaries` function depends on the following modules:
- `autodoc.parser`: Provides the `FileMetadata` and `Symbol` classes for representing file and symbol information.
- `autodoc.prompts`: Provides the `PromptBuilder` class for building prompts.

## Examples & Notes
Here is a brief usage snippet demonstrating how the `PromptBuilder` class can be used:

```python
from autodoc.parser import FileMetadata, Symbol
from autodoc.prompts import PromptBuilder

# Create a file metadata object
meta = FileMetadata(
    path="main.py",
    language="python",
    imports=["import utils"],
    symbols=[Symbol(name="start", kind="function", start_line=1, end_line=3, parameters="port")],
    source_code="def start(port): pass",
    line_count=1,
)

# Create a dictionary of child summaries
child_summaries = {
    "utils.py": "Provides port parsing and validation routines.",
}

# Create a PromptBuilder instance and build a prompt
builder = PromptBuilder()
user_prompt = builder.build_file_prompt(meta, child_summaries=child_summaries)

# Print the generated prompt
print(user_prompt)
```

This function is part of a larger testing suite to ensure that the `PromptBuilder` class functions correctly in various scenarios.