# `src/autodoc/generator.py`

## Overview
The `generator.py` file contains the `DocGenerator` class, which orchestrates the bottom-up documentation generation process. It uses a language model backend (`BaseLLMBackend`) to generate documentation for a list of files, leveraging their dependencies and summaries. The class provides methods to generate documentation for a single file and for all files in a specified order.

## Classes & Types

### Class `DocGenerator`
**Role**: Orchestrates the bottom-up documentation generation process using child summaries as context.

**Constructors**:
- `__init__(self, llm: BaseLLMBackend, context_budget: int = 2048)`
  - **Parameters**:
    - `llm`: An instance of `BaseLLMBackend` used to generate documentation.
    - `context_budget`: An integer representing the maximum number of tokens to consider for context (default is 2048).
  - **Returns**: None
  - **Exceptions**: None

**Properties**:
- `llm`: The language model backend used for documentation generation.
- `prompts`: An instance of `PromptBuilder` for building prompts.
- `context_budget`: The maximum number of tokens to consider for context.
- `generated_docs`: A dictionary mapping file paths to their full markdown documentation.
- `generated_summaries`: A dictionary mapping file paths to their generated summaries.

**Methods**:
- `generate_all(self, ordered_files: list[FileMetadata], dep_graph: DiGraph) -> dict[str, str]`
  - **Parameters**:
    - `ordered_files`: A list of `FileMetadata` objects representing the files to document, ordered bottom-up.
    - `dep_graph`: A directed graph representing the dependency relationships between files.
  - **Returns**: A dictionary mapping file paths to their full markdown documentation.
  - **Exceptions**: None

- `generate_single(self, file_meta: FileMetadata, dep_graph: DiGraph) -> str`
  - **Parameters**:
    - `file_meta`: A `FileMetadata` object representing the file to document.
    - `dep_graph`: A directed graph representing the dependency relationships between files.
  - **Returns**: The full markdown documentation for the specified file.
  - **Exceptions**: None

- `_get_child_summaries(self, file_meta: FileMetadata, dep_graph: DiGraph) -> dict[str, str]`
  - **Parameters**:
    - `file_meta`: A `FileMetadata` object representing the file to document.
    - `dep_graph`: A directed graph representing the dependency relationships between files.
  - **Returns**: A dictionary mapping file paths to their generated summaries.
  - **Exceptions**: None

- `_extract_summary(self, full_doc: str, max_length: int = 500) -> str`
  - **Parameters**:
    - `full_doc`: The full markdown documentation for a file.
    - `max_length`: The maximum length of the summary (default is 500 characters).
  - **Returns**: A concise summary of the documentation.
  - **Exceptions**: None

## Functions
No standalone functions are defined in this file.

## Dependencies & Integration
The `DocGenerator` class depends on the following modules:
- `autodoc.graph.DiGraph`: For representing the dependency graph.
- `rich.console.Console`: For console output.
- `rich.progress.Progress`: For progress bar display.
- `autodoc.llm.base.BaseLLMBackend`: For language model backend.
- `autodoc.parser.FileMetadata`: For file metadata.
- `autodoc.prompts.PromptBuilder`: For building prompts.

The `generate_all` method uses a progress bar to display the documentation generation process. The `generate_single` method leverages the language model backend to generate documentation for a single file, using summaries from its dependencies.

## Examples & Notes
### Example Usage
```python
from autodoc.generator import DocGenerator
from autodoc.llm.openai import OpenAI
from autodoc.parser import parse_files
from autodoc.graph import build_dependency_graph

# Initialize language model backend
llm = OpenAI(api_key="your_api_key")

# Parse files and build dependency graph
files = parse_files("path/to/source/code")
dep_graph = build_dependency_graph(files)

# Initialize DocGenerator
doc_generator = DocGenerator(llm)

# Generate documentation
docs = doc_generator.generate_all(files, dep_graph)

# Output generated documentation
for path, doc in docs.items():
    print(f"Documentation for {path}:")
    print(doc)
```

### Notes
- The `DocGenerator` class uses the `rich` library for console output and progress bar display, which provides a more user-friendly interface.
- The `generate_all` method ensures that documentation is generated in a bottom-up order, leveraging summaries from dependencies.
- The `generate_single` method handles exceptions gracefully, logging errors and providing fallback documentation.