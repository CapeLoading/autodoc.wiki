# AutoDoc Configuration

## Overview
This file, `autodoc.example.yaml`, serves as the configuration file for the AutoDoc tool. It defines settings and parameters that control how the tool processes and documents your project's source code. The configuration includes details about the language model, output format, and various processing options.

## Classes & Types
### Configuration
- **Role**: Represents the configuration settings for the AutoDoc tool.
- **Properties**:
  - `backend`: Specifies the language model backend to use, either "ollama" or "openai".
  - `model`: The name of the model to use with the specified backend.
  - `output_dir`: The directory where the generated documentation will be written.
  - `output_format`: The format of the output documentation, either "wiki" (GitHub Wiki) or "flat" (simple markdown).
  - `context_limit`: The maximum number of tokens allowed in the context window.
  - `max_file_size`: The maximum file size (in bytes) that will be processed.
  - `exclude`: A list of glob patterns to exclude from processing.
  - `languages`: (Optional) A dictionary to override language detection for specific file extensions.

## Functions
### None

## Dependencies & Integration
The configuration file does not directly interact with any external dependencies. However, it is used by the AutoDoc tool to determine how to process and document your project's source code.

## Examples & Notes
To use this configuration file, place it as `autodoc.yaml` in the root directory of your project. Ensure that the `backend` and `model` settings are correctly configured for your needs. The `output_dir` should point to a valid directory where you want the documentation to be generated. The `exclude` list can be customized to exclude specific files or directories from the documentation process.

For more advanced usage, you can override language detection for specific file extensions by adding entries to the `languages` dictionary.