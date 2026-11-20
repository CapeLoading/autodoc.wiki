# File: `src/autodoc/prompts.py`

## Overview
This file contains the `PromptBuilder` class, which is responsible for constructing system and user prompts tailored for generating comprehensive Markdown documentation for source code files. The `PromptBuilder` class provides methods to format symbols from the AST, truncate child documentation summaries, and build the final user prompt.

## Classes & Types

### Class: `PromptBuilder`
**Role**: Constructs system and user prompts for bottom-up code documentation.

**Constructors**: None

**Properties**: None

**Methods**:
- **Method**: `system_prompt()`
  - **Parameters**: None
  - **Return Type**: `str`
  - **Behavior**: Returns a system prompt establishing the technical writer persona.
  - **Exceptions**: None

- **Method**: `build_file_prompt(file_meta: FileMetadata, child_summaries: dict[str, str] | None = None, context_budget: int = 2048)`
  - **Parameters**:
    - `file_meta`: `FileMetadata` - Metadata of the file to be documented.
    - `child_summaries`: `dict[str, str] | None` - Optional dictionary of child module documentation summaries.
    - `context_budget`: `int` - Maximum number of characters to allocate for child documentation summaries.
  - **Return Type**: `str`
  - **Behavior**: Constructs a user prompt containing code, symbols, and child module documentation.
  - **Exceptions**: None

- **Method**: `_format_symbols_summary(symbols: list[Symbol])`
  - **Parameters**:
    - `symbols`: `list[Symbol]` - List of symbols extracted from the AST.
  - **Return Type**: `str`
  - **Behavior**: Formats extracted symbols into a bulleted list.
  - **Exceptions**: None

- **Method**: `_truncate_child_docs(child_summaries: dict[str, str], budget_chars: int)`
  - **Parameters**:
    - `child_summaries`: `dict[str, str]` - Dictionary of child module documentation summaries.
    - `budget_chars`: `int` - Maximum number of characters to allocate for child documentation summaries.
  - **Return Type**: `str`
  - **Behavior**: Combines child documentation summaries, respecting the character budget.
  - **Exceptions**: None

## Functions
None

## Dependencies & Integration
The `PromptBuilder` class depends on the `FileMetadata` and `Symbol` classes from the `autodoc.parser` module. The `PromptBuilder` uses these classes to extract and format symbols from the AST and to construct the final user prompt.

## Examples & Notes
Here is a brief usage snippet demonstrating how to use the `PromptBuilder` class:

```python
from autodoc.prompts import PromptBuilder
from autodoc.parser import FileMetadata, Symbol

# Create a FileMetadata object
file_meta = FileMetadata(
    path="src/autodoc/prompts.py",
    language="python",
    line_count=109,
    source_code="... (source code here) ..."
)

# Create a Symbol object
symbol = Symbol(
    name="PromptBuilder",
    kind="class",
    start_line=8,
    end_line=108,
    parameters="..."
)

# Create a PromptBuilder object
prompt_builder = PromptBuilder()

# Build the user prompt
user_prompt = prompt_builder.build_file_prompt(file_meta, child_summaries={"child_module.py": "Documentation of child module."})

# Print the user prompt
print(user_prompt)
```

Key architectural patterns used in this module include:
- **Dependency Injection**: The `PromptBuilder` class accepts `FileMetadata` and `Symbol` objects as parameters, allowing for flexible and testable code.
- **Character Budgeting**: The `_truncate_child_docs` method ensures that the combined child documentation summaries do not exceed a specified character budget, preventing the prompt from becoming too long.

Side effects:
- The `PromptBuilder` class does not have any side effects. It only constructs and returns strings based on the input parameters.