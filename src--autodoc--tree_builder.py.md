# File: `src/autodoc/tree_builder.py`

## Overview
The `tree_builder.py` file is a module that builds a dependency graph from source files and computes a bottom-up processing order. It uses a directed acyclic graph (DAG) to represent the dependencies between files and resolves import statements to determine the correct file paths. The module includes a `DependencyTreeBuilder` class with methods to build the graph, resolve imports, clean import targets, and break cycles in the graph.

## Classes & Types

### Class `DependencyTreeBuilder`
**Role**: Analyzes imports across files, builds a DAG, and determines the bottom-up processing order.

**Constructors**: None

**Properties**: None

**Methods**:
- **`build(self, files: list[FileMetadata], project_root: Path) -> tuple[list[FileMetadata], DiGraph]`**
  - **Parameters**:
    - `files`: A list of `FileMetadata` objects representing the source files.
    - `project_root`: A `Path` object representing the root directory of the project.
  - **Return Type**: A tuple containing a list of `FileMetadata` objects sorted in a bottom-up order and a `DiGraph` object representing the dependency graph.
  - **Behavior**: Constructs a directed graph where an edge (A -> B) means file A imports/depends on file B. It resolves imports, breaks any circular dependencies, and performs a topological sort to determine the bottom-up order of files.

- **`_resolve_import(self, raw_import: str, source_file: FileMetadata, all_file_paths: set[str], project_root: Path) -> str | None`**
  - **Parameters**:
    - `raw_import`: A string representing the raw import statement.
    - `source_file`: A `FileMetadata` object representing the source file containing the import statement.
    - `all_file_paths`: A set of strings representing all file paths in the project.
    - `project_root`: A `Path` object representing the root directory of the project.
  - **Return Type**: A string representing the resolved file path or `None` if the import cannot be resolved.
  - **Behavior**: Resolves a raw import statement to a relative project file path based on the language of the source file.

- **`_clean_import_target(self, raw_import: str, language: str) -> str | None`**
  - **Parameters**:
    - `raw_import`: A string representing the raw import statement.
    - `language`: A string representing the language of the source file.
  - **Return Type**: A string representing the module/path portion of the import statement or `None` if the import cannot be cleaned.
  - **Behavior**: Extracts the module/path portion from an import statement based on the language of the source file.

- **`_break_cycles(self, graph: DiGraph) -> DiGraph`**
  - **Parameters**:
    - `graph`: A `DiGraph` object representing the dependency graph.
  - **Return Type**: A `DiGraph` object with circular dependencies broken.
  - **Behavior**: Detects and removes edges that cause circular dependencies in the graph.

## Functions
No standalone functions are provided in this file.

## Dependencies & Integration
The `tree_builder.py` module depends on the following classes and functions from the `autodoc.graph` and `autodoc.parser` modules:
- `DiGraph` and related functions (`find_cycle`, `topological_sort`) from `autodoc.graph`.
- `FileMetadata` from `autodoc.parser`.

The module uses these dependencies to build the dependency graph, resolve imports, and perform topological sorting.

## Examples & Notes
### Usage Example
```python
from autodoc.tree_builder import DependencyTreeBuilder
from autodoc.parser import FileMetadata
from pathlib import Path

# Example list of FileMetadata objects
files = [
    FileMetadata(path="src/main.py", language="python", imports=["utils.helpers"]),
    FileMetadata(path="src/utils/helpers.py", language="python", imports=[""]),
    FileMetadata(path="src/utils/__init__.py", language="python", imports=[""]),
]

# Create an instance of DependencyTreeBuilder
builder = DependencyTreeBuilder()

# Build the dependency graph and get the bottom-up order
ordered_files, graph = builder.build(files, project_root=Path("src"))

# Print the ordered files
for file in ordered_files:
    print(file.path)
```

### Notes
- The module handles different import styles for C/C++, JavaScript/TypeScript/TSX, and Python.
- Circular dependencies are detected and broken to ensure the graph remains a DAG.
- The topological sort is reversed to get a bottom-up order of files, where dependencies are processed before dependants.