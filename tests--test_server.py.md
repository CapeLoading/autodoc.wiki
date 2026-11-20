# File: `tests/test_server.py`

## Overview
This file contains unit tests for a local documentation server. The server is designed to serve HTML and Markdown files from a specified directory. The tests verify that the server correctly handles requests for HTML and raw Markdown files, and that it blocks path traversal attacks.

## Classes & Types
### Class: `TestHandler`
**Role**: This class extends `DocHandler` and overrides the `log_message` method to suppress logging during tests.

**Constructors**:
- `TestHandler()`: Initializes a new instance of `TestHandler`.

**Properties**:
- None

**Methods**:
- `log_message(format, *args)`: Overrides the base class method to suppress logging.

## Functions
### Function: `test_server_serves_html_and_markdown(tmp_path: Path)`
**Parameters**:
- `tmp_path: Path`: A temporary directory provided by the test framework.

**Return Type**: `None`

**Behavior**:
This function tests the local documentation server by performing the following steps:
1. Creates a temporary directory and populates it with a sidebar and a Markdown file.
2. Defines a custom handler class `TestHandler` that extends `DocHandler` and overrides the `log_message` method to suppress logging.
3. Starts a TCP server on a random port using the custom handler.
4. Fetches the index.html file and verifies that it returns a 200 status code and the correct content type.
5. Fetches the raw Markdown file and verifies that it returns a 200 status code and the correct content type.
6. Attempts to fetch a file using path traversal and verifies that it returns a 403 or 404 status code.
7. Shuts down the server.

## Dependencies & Integration
The test depends on the `DocHandler` class and the `HTML_TEMPLATE` from the `autodoc.server` module. It also uses the `socketserver` and `urllib.request` modules for server setup and HTTP requests.

## Examples & Notes
```python
# Example usage of the test function
import pytest

@pytest.mark.parametrize("tmp_path", [pytest.fixture("tmp_path")])
def test_server_serves_html_and_markdown(tmp_path):
    # Test code here
```

This module demonstrates the use of unit testing to ensure that a server correctly serves files and handles security vulnerabilities such as path traversal.