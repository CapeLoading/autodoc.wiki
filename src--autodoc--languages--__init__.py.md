# File: `src/autodoc/languages/__init__.py`

## Overview
This file serves as the entry point for language-specific configurations and tree-sitter queries within the `autodoc` package. It exports two primary constants: `LANGUAGE_QUERIES` and `EXTENSION_MAP`, which are essential for managing and querying code in various programming languages.

## Classes & Types
### None

## Functions
### None

## Dependencies & Integration
- **`autodoc.languages.registry`**: This module is imported to provide the `LANGUAGE_QUERIES` and `EXTENSION_MAP` constants. These constants are used to store and access language-specific queries and file extension mappings, respectively.

## Examples & Notes
- **Usage**: This module is typically imported by other parts of the `autodoc` package to access language-specific queries and file extension mappings. For example:
  ```python
  from autodoc.languages import LANGUAGE_QUERIES, EXTENSION_MAP

  # Accessing a language query
  python_query = LANGUAGE_QUERIES['python']

  # Accessing a file extension mapping
  python_extension = EXTENSION_MAP['python']
  ```
- **Key Architectural Pattern**: This module follows a simple registry pattern to manage language-specific configurations, ensuring that queries and mappings are centralized and easily accessible throughout the application.