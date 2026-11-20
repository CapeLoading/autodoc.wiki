# File: `tests/test_cli_e2e.py`

## Overview
This file contains end-to-end integration tests for the AutoDoc CLI commands. It uses the `click` library for testing the command-line interface and `pytest` for assertions. The tests cover the help command and the generate and update commands, ensuring that the CLI functions as expected.

## Functions

### `test_cli_help()`
- **Description**: Tests the help command to ensure it displays the expected output.
- **Parameters**: None
- **Return Value**: None
- **Behavior**: Invokes the `main` function with the `--help` argument and checks if the output contains the expected commands (`generate`, `update`, `push`).

### `test_cli_generate_and_update(tmp_path: Path)`
- **Description**: Tests the generate and update commands to ensure they correctly generate and update documentation.
- **Parameters**:
  - `tmp_path: Path`: A temporary directory provided by `pytest` for testing.
- **Return Value**: None
- **Behavior**:
  - Creates a sample project with a `utils.py` and `main.py` file.
  - Mocks the Ollama backend to simulate a successful connection and generate documentation.
  - Runs the `generate` command and checks if the documentation files are created.
  - Runs the `update` command twice: once when nothing has changed and once when the `utils.py` file has been modified. Checks if the documentation is updated accordingly.

## Dependencies & Integration
This module integrates with the `click` library for command-line interface testing and the `autodoc.cli` module for the actual CLI commands. It uses the `pytest` framework for assertions and mocking the Ollama backend to simulate the generation of documentation.

## Examples & Notes
The `test_cli_generate_and_update` function demonstrates how to use the `CliRunner` from `click.testing` to invoke the CLI commands and verify their behavior. The test ensures that the documentation is generated and updated correctly based on changes in the project files.