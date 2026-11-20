# GitHub Wiki Documentation Generator

## Overview
The `WikiWriter` class in the `src/autodoc/wiki.py` file is designed to generate a GitHub Wiki compatible documentation repository. It processes a dictionary of generated documentation pages, a dependency graph, and project metadata to create a structured set of Markdown files that include cross-links, a home page, a sidebar, and a footer.

## Classes & Types

### Class `WikiWriter`
The `WikiWriter` class is responsible for generating a complete GitHub Wiki documentation repository.

#### Constructor
- **Parameters**:
  - `None`
- **Returns**:
  - **None**

#### Methods
- **Method `write_wiki`**
  - **Parameters**:
    - `generated_docs`: A dictionary where keys are relative file paths and values are the corresponding documentation content.
    - `dep_graph`: A dependency graph representing the relationships between files.
    - `project_name`: The name of the project.
    - `model_name`: The name of the AI model used for documentation generation.
    - `output_dir`: The directory where the generated documentation files will be written.
  - **Returns**:
    - **None**
  - **Behavior**:
    - Creates the output directory if it does not exist.
    - Writes each documentation page with cross-links.
    - Writes the `Home.md` file.
    - Writes the `_Sidebar.md` file.
    - Writes the `_Footer.md` file.

- **Method `_path_to_wiki_slug`**
  - **Parameters**:
    - `rel_path`: A relative file path.
  - **Returns**:
    - A string representing the GitHub Wiki page name.
  - **Behavior**:
    - Converts a relative file path to a GitHub Wiki page name by replacing slashes with `--`.

- **Method `_inject_cross_links`**
  - **Parameters**:
    - `content`: The content of the current documentation page.
    - `current_file`: The relative file path of the current documentation page.
    - `dep_graph`: A dependency graph representing the relationships between files.
    - `all_docs`: A dictionary of all generated documentation pages.
  - **Returns**:
    - The content with cross-links to imported modules and modules that import this one.
  - **Behavior**:
    - Identifies dependencies and dependents of the current file.
    - Appends a section linking to these modules.

- **Method `_write_home`**
  - **Parameters**:
    - `generated_docs`: A dictionary where keys are relative file paths and values are the corresponding documentation content.
    - `dep_graph`: A dependency graph representing the relationships between files.
    - `project_name`: The name of the project.
    - `model_name`: The name of the AI model used for documentation generation.
    - `output_dir`: The directory where the generated documentation files will be written.
  - **Returns**:
    - **None**
  - **Behavior**:
    - Creates the `Home.md` landing page with a summary of project modules and dependency architecture.

- **Method `_write_sidebar`**
  - **Parameters**:
    - `generated_docs`: A dictionary where keys are relative file paths and values are the corresponding documentation content.
    - `project_name`: The name of the project.
    - `output_dir`: The directory where the generated documentation files will be written.
  - **Returns**:
    - **None**
  - **Behavior**:
    - Creates the `_Sidebar.md` persistent navigation menu.

- **Method `_write_footer`**
  - **Parameters**:
    - `model_name`: The name of the AI model used for documentation generation.
    - `output_dir`: The directory where the generated documentation files will be written.
  - **Returns**:
    - **None**
  - **Behavior**:
    - Creates the `_Footer.md` persistent footer.

- **Method `_sanitize_mermaid_id`**
  - **Parameters**:
    - `path`: A file path.
  - **Returns**:
    - A sanitized string suitable for use as a Mermaid diagram node ID.
  - **Behavior**:
    - Replaces slashes, backslashes, dots, and hyphens with underscores.

- **Method `_extract_summary_line`**
  - **Parameters**:
    - `doc`: The content of a documentation page.
  - **Returns**:
    - A single concise line for the summary table.
  - **Behavior**:
    - Extracts the first non-header, non-quote, non-bullet line from the documentation content.

## Functions
No standalone functions are defined in this file.

## Dependencies & Integration
The `WikiWriter` class depends on the following modules:
- `autodoc.graph.DiGraph`: A dependency graph representing the relationships between files.
- `autodoc.languages.registry.EXTENSION_MAP`: A mapping of file extensions to programming languages.

The `WikiWriter` class integrates with these dependencies by using them to process the generated documentation pages and create the necessary navigation and footer files.

## Examples & Notes
Here is a brief usage snippet:

```python
from autodoc.wiki import WikiWriter
from autodoc.graph import DiGraph
from pathlib import Path

# Example data
generated_docs = {
    "src/api/routes.py": "# API Routes\n\nThis section describes the API routes.",
    "src/models/user.py": "# User Model\n\nThis section describes the User model."
}
dep_graph = DiGraph()
dep_graph.add_edge("src/api/routes.py", "src/models/user.py")
project_name = "MyProject"
model_name = "AutoDoc"
output_dir = Path("output/wiki")

# Create WikiWriter instance and write documentation
wiki_writer = WikiWriter()
wiki_writer.write_wiki(generated_docs, dep_graph, project_name, model_name, output_dir)
```

Key architectural patterns used in this file include:
- **Dependency Injection**: The `write_wiki` method accepts dependencies such as the dependency graph and generated documentation, promoting loose coupling and testability.
- **Template Method Pattern**: The `write_wiki` method orchestrates the generation of different files (Home.md, _Sidebar.md, _Footer.md) by calling specialized methods (`_write_home`, `_write_sidebar`, `_write_footer`), adhering to the template method pattern.

Side effects include:
- Writing files to the specified output directory.
- Generating cross-links and dependency information in the documentation pages.