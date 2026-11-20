# `src/autodoc/output.py`

## Overview
This file contains the `OutputWriter` class, which is responsible for writing documentation as Markdown files. It mirrors the project folder structure and includes an index file (`index.md`) that provides a summary of all documented files and, optionally, a dependency architecture diagram.

## Classes & Types

### Class `OutputWriter`
**Role**: Writes documentation as Markdown files mirroring the project folder structure.

**Constructors**: None

**Properties**: None

**Methods**:

1. **Method `write`**
   - **Parameters**:
     - `generated_docs`: A dictionary where keys are relative file paths and values are the corresponding Markdown content.
     - `output_dir`: The directory where the Markdown files will be written.
     - `project_name`: The name of the project.
     - `model_name`: The name of the model used for documentation generation.
     - `dep_graph`: An optional directed graph representing the dependency architecture.
   - **Return Type**: `None`
   - **Behavior**: Writes all Markdown files to `output_dir` mirroring the project structure. It also creates an `index.md` file summarizing the documented files and, if provided, the dependency architecture.

2. **Method `_write_index`**
   - **Parameters**:
     - `generated_docs`: A dictionary where keys are relative file paths and values are the corresponding Markdown content.
     - `output_dir`: The directory where the Markdown files will be written.
     - `project_name`: The name of the project.
     - `model_name`: The name of the model used for documentation generation.
     - `dep_graph`: An optional directed graph representing the dependency architecture.
   - **Return Type**: `None`
   - **Behavior**: Creates an `index.md` summary landing page. It includes a table of documented files and, if provided, a dependency architecture diagram using Mermaid syntax.

3. **Method `_extract_first_sentence`**
   - **Parameters**:
     - `doc`: A string containing the Markdown content.
   - **Return Type**: `str`
   - **Behavior**: Extracts the first descriptive sentence from the provided Markdown content. If no sentence is found, it returns "Source code module".

## Functions
None

## Dependencies & Integration
The `OutputWriter` class depends on the `DiGraph` class from the `autodoc.graph` module for handling dependency architecture. It also uses the `pathlib.Path` class for file path operations and the `logging` module for logging.

## Examples & Notes
Here is a brief usage snippet demonstrating how to use the `OutputWriter` class:

```python
from pathlib import Path
from autodoc.output import OutputWriter
from autodoc.graph import DiGraph

# Create an instance of OutputWriter
output_writer = OutputWriter()

# Example dictionary of generated Markdown files
generated_docs = {
    "README.md": "# Project README",
    "src/main.py": "```python\n# Main application code\n```"
}

# Create a dependency graph
dep_graph = DiGraph()
dep_graph.add_edge("README.md", "src/main.py")

# Write the documentation
output_writer.write(
    generated_docs=generated_docs,
    output_dir=Path("docs"),
    project_name="MyProject",
    model_name="GPT-3",
    dep_graph=dep_graph
)
```

This example demonstrates how to create an instance of `OutputWriter`, provide a dictionary of generated Markdown files, create a dependency graph, and then write the documentation to the specified output directory.