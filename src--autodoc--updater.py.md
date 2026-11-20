# File: `src/autodoc/updater.py`

## Overview
The `src/autodoc/updater.py` file contains the `IncrementalUpdater` class, which manages incremental documentation updates by tracking file hashes and affected dependents. This class uses a dependency graph to propagate changes upwards, ensuring that any file that depends on a changed file is also updated. The updater also saves and loads state information to track changes and avoid unnecessary re-generations.

## Classes & Types

### Class `IncrementalUpdater`
**Role**: Manages incremental documentation updates by tracking file hashes and affected dependents.

**Constructors**: None

**Properties**: None

**Methods**:

1. **Method `get_files_to_update`**
   - **Parameters**:
     - `all_files`: A list of `FileMetadata` objects representing all files.
     - `dep_graph`: A `DiGraph` object representing the dependency graph.
     - `output_dir`: A `Path` object representing the output directory.
   - **Return Type**: `list[FileMetadata]`
   - **Behavior**: Identifies which files need documentation regeneration based on changes in file content and dependencies. It propagates changes upwards in the dependency tree to ensure all dependent files are updated.
   - **Exceptions**: None

2. **Method `save_state`**
   - **Parameters**:
     - `files`: A list of `FileMetadata` objects representing all files.
     - `generated_docs`: A dictionary mapping file paths to generated documentation content.
     - `output_dir`: A `Path` object representing the output directory.
     - `model_name`: A string representing the model name.
   - **Return Type**: `None`
   - **Behavior**: Updates or creates the `.autodoc-state.json` file with source and doc hashes.
   - **Exceptions**: None

3. **Method `save_state_from_docs`**
   - **Parameters**:
     - `generated_docs`: A dictionary mapping file paths to generated documentation content.
     - `output_dir`: A `Path` object representing the output directory.
     - `model_name`: A string representing the model name.
   - **Return Type**: `None`
   - **Behavior**: Fallback method to save state when `FileMetadata` list is not directly supplied.
   - **Exceptions**: None

4. **Method `load_existing_docs`**
   - **Parameters**:
     - `output_dir`: A `Path` object representing the output directory.
   - **Return Type**: `dict[str, str]`
   - **Behavior**: Reads back existing markdown documents from the output directory.
   - **Exceptions**: None

5. **Method `_load_state`**
   - **Parameters**:
     - `output_dir`: A `Path` object representing the output directory.
   - **Return Type**: `dict`
   - **Behavior**: Loads the state from the `.autodoc-state.json` file.
   - **Exceptions**: None

6. **Method `_hash_content`**
   - **Parameters**:
     - `text`: A string representing the content to hash.
   - **Return Type**: `str`
   - **Behavior**: Returns a SHA-256 hash of the given text.
   - **Exceptions**: None

## Functions
None

## Dependencies & Integration
The `IncrementalUpdater` class depends on the following modules:
- `autodoc.graph`: For the `DiGraph` class and related functions like `ancestors` and `topological_sort`.
- `autodoc.parser`: For the `FileMetadata` class.

The class integrates with these dependencies by using them to manage file dependencies and track changes.

## Examples & Notes
### Example Usage
```python
from autodoc.updater import IncrementalUpdater
from autodoc.parser import FileMetadata
from autodoc.graph import DiGraph

# Create an instance of IncrementalUpdater
updater = IncrementalUpdater()

# Example files and dependency graph
files = [FileMetadata(path="src/api/routes.py", source_code="..."), ...]
dep_graph = DiGraph()
dep_graph.add_edges_from([("src/api/routes.py", "src/api/utils.py"), ...])

# Get files to update
files_to_update = updater.get_files_to_update(files, dep_graph, Path("output"))

# Save state
updater.save_state(files, {f.path: f"doc for {f.path}" for f in files}, Path("output"), "model_v1")
```

### Key Architectural Patterns
- **Dependency Injection**: The `IncrementalUpdater` class uses dependency injection for the `DiGraph` and `FileMetadata` objects, making it flexible and testable.
- **State Management**: The class manages state using a JSON file, ensuring that changes are tracked and can be reused across runs.

### Side Effects
- **File I/O**: The class performs file I/O operations to read and write the state file and documentation files.
- **Hashing**: The class uses hashing to detect changes in file content, which can be computationally expensive for large files.