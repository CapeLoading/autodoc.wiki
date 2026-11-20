# `src/autodoc/config.py`

## Overview
This file contains the configuration loading and management logic for the AutoDoc tool. It defines a data class `AutoDocConfig` to hold configuration settings and a function `load_config` to load and merge these settings from a YAML file and command-line overrides.

## Classes & Types

### Class `AutoDocConfig`
This data class represents the configuration model for AutoDoc. It includes various properties to customize the behavior of the tool, such as project path, output directory, backend, model, API keys, and more.

#### Properties
- `project_path`: `Path` - The root path of the project to document.
- `output_dir`: `str` - The directory where the documentation will be output. Default is "docs".
- `backend`: `str` - The backend service to use, either "ollama" or "openai". Default is "ollama".
- `model`: `str | None` - The specific model to use with the backend. Default is `None`.
- `api_key`: `str | None` - The API key for the backend service. Default is `None`.
- `api_base`: `str | None` - The base URL for the backend API. Default is `None`.
- `context_limit`: `int` - The maximum context length for the model. Default is 4096.
- `max_file_size`: `int` - The maximum file size to process. Default is 50000.
- `exclude`: `list[str]` - A list of file patterns to exclude from documentation. Default is an empty list.
- `languages`: `dict[str, str]` - A dictionary mapping language codes to language names. Default is an empty dictionary.
- `verbose`: `bool` - Whether to enable verbose logging. Default is `False`.
- `output_format`: `str` - The format of the output documentation, either "wiki" or "flat". Default is "wiki".

#### Methods
- `effective_model(self) -> str`: Returns the effective model to use, either the user-specified model or a default based on the backend.

### Function `load_config`
This function loads the configuration from a YAML file and merges it with any command-line overrides.

#### Parameters
- `project_path`: `str | Path` - The root path of the project to document.
- `cli_overrides`: `dict[str, Any] | None` - Explicit CLI options to override any file-based config. Default is `None`.

#### Return Value
- `AutoDocConfig`: The loaded configuration.

#### Behavior
- The function first resolves the project path.
- It then searches for configuration files (`autodoc.yaml`, `autodoc.yml`, `.autodoc.yaml`, `.autodoc.yml`) in the project root and loads the first one it finds.
- If a YAML file is found, it attempts to parse it and merge it with any CLI overrides.
- If no configuration file is found, it uses default values.
- The function returns an instance of `AutoDocConfig` with the merged configuration.

## Dependencies & Integration
The `load_config` function depends on the `yaml` library for parsing YAML files and the `pathlib` library for handling file paths. It also uses Python's built-in `logging` module for logging.

## Examples & Notes
Here is an example of how to use the `load_config` function:

```python
from autodoc.config import load_config

config = load_config("/path/to/project", {"output_dir": "output"})
print(config.output_dir)  # Output: output
```

This example demonstrates loading the configuration for a project located at `/path/to/project` and overriding the `output_dir` with a custom value.