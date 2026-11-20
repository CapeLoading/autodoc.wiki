# File: `tests/test_tree_builder.py`

## Overview
This file contains unit tests for the `DependencyTreeBuilder` class, which is responsible for constructing a dependency tree and performing topological sorting of Python files based on their import relationships. The tests ensure that modules are ordered correctly, with leaf modules appearing first, and that circular imports are handled gracefully without causing infinite loops or crashes.

## Classes & Types
### Class: `DependencyTreeBuilder`
This class is not explicitly defined in the provided code but is referenced in the tests. It is assumed to be part of the `autodoc.tree_builder` module and is responsible for building the dependency tree and performing topological sorting.

#### Methods
- **Method**: `build(files: List[FileMetadata], tmp_path: Path) -> Tuple[List[FileMetadata], Dict[str, List[str]]]`
  - **Parameters**:
    - `files`: A list of `FileMetadata` objects representing the Python files to be analyzed.
    - `tmp_path`: A temporary path for storing intermediate files.
  - **Return Type**: A tuple containing a list of `FileMetadata` objects ordered according to their dependencies and a dictionary representing the dependency graph.
  - **Exceptions**: None

## Functions
### Function: `test_tree_builder_bottom_up_order(tmp_path: Path)`
This function tests the `DependencyTreeBuilder` to ensure that leaf modules (those imported by others) appear first in the order.

#### Parameters
- `tmp_path`: A temporary path for storing intermediate files.

#### Return Value
- None

#### Behavior
- Creates `FileMetadata` objects for a root module, an API module, and a leaf module.
- Initializes a `DependencyTreeBuilder` and builds the dependency tree.
- Asserts that the leaf module appears before the API module, and the API module appears before the root module in the ordered list.

### Function: `test_tree_builder_handles_cycles(tmp_path: Path)`
This function tests the `DependencyTreeBuilder` to ensure that circular imports between modules are handled gracefully.

#### Parameters
- `tmp_path`: A temporary path for storing intermediate files.

#### Return Value
- None

#### Behavior
- Creates `FileMetadata` objects for two modules that circularly import each other.
- Initializes a `DependencyTreeBuilder` and builds the dependency tree.
- Asserts that both modules are included in the ordered list and that there are no infinite loops or crashes.

## Dependencies & Integration
The tests depend on the `FileMetadata` class from the `autodoc.parser` module and the `DependencyTreeBuilder` class from the `autodoc.tree_builder` module. The `FileMetadata` class is used to represent Python files, and the `DependencyTreeBuilder` class is used to build the dependency tree and perform topological sorting.

## Examples & Notes
- The tests use `FileMetadata` objects to simulate Python files and their import relationships.
- The `tmp_path` parameter is used to store intermediate files, although it is not used in the actual tests.
- The tests ensure that the dependency tree is built correctly and that circular imports are handled gracefully.