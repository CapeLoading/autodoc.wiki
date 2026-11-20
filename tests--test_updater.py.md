# File: `tests/test_updater.py`

## Overview
This file contains unit tests for the `IncrementalUpdater` class in the `autodoc.updater` module. The tests focus on verifying that the updater correctly detects changes in source files and propagates those changes to dependent files, while leaving unrelated files unchanged.

## Classes & Types
### Class: `IncrementalUpdater`
- **Role**: Manages the detection and propagation of changes in source files.
- **Constructors**: None
- **Properties**: None
- **Methods**:
  - `save_state(all_files: List[FileMetadata], docs: Dict[str, str], tmp_path: Path, model_version: str) -> None`: Saves the current state of files and their documentation.
  - `get_files_to_update(current_files: List[FileMetadata], dep_graph: DiGraph, tmp_path: Path) -> List[FileMetadata]`: Determines which files need to be updated based on changes in the current files and their dependencies.

## Functions
### Function: `test_incremental_detects_changes_and_propagates(tmp_path: Path)`
- **Parameters**:
  - `tmp_path: Path`: A temporary directory path for storing test files.
- **Return Type**: `None`
- **Behavior**: This function tests the `IncrementalUpdater` class by simulating a scenario where a file (`leaf.py`) is modified. It then checks if the updater correctly identifies that both `leaf.py` and its dependent `parent.py` need to be updated, while `other.py` remains unchanged.

## Dependencies & Integration
The test depends on the following modules:
- `autodoc.graph.DiGraph`: Used to represent the dependency graph between files.
- `autodoc.parser.FileMetadata`: Represents metadata of a source file.

The `IncrementalUpdater` class is tested in isolation, and the test ensures that it correctly identifies changes and propagates them based on the dependency graph.

## Examples & Notes
```python
# Example usage of the test function
test_incremental_detects_changes_and_propagates(tmp_path)
```

Key architectural patterns:
- **Dependency Injection**: The test uses a temporary directory (`tmp_path`) to simulate file operations without affecting the actual file system.
- **Mocking**: The test does not explicitly mock any dependencies, relying on the actual implementation of `IncrementalUpdater` and its methods.

Side effects:
- The test creates temporary files in the provided `tmp_path` directory, which should be cleaned up after the test to avoid file system clutter.