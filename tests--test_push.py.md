# File: `tests/test_push.py`

## Overview
This file contains unit tests for the `WikiPusher` class, which is part of the `autodoc.push` module. The tests focus on the `_resolve_wiki_url` method, ensuring it correctly resolves the URL for a GitHub wiki based on different input formats.

## Functions

### `test_resolve_wiki_url()`
- **Description**: Tests the `_resolve_wiki_url` method of the `WikiPusher` class to ensure it correctly resolves the URL for a GitHub wiki.
- **Parameters**: None
- **Returns**: None
- **Behavior**:
  - The function creates an instance of `WikiPusher`.
  - It asserts that the `_resolve_wiki_url` method correctly converts various input URLs into the expected wiki URL format.
  - The test cases cover different URL formats, including HTTPS and SSH protocols, and ensure the method handles them correctly.

## Examples & Notes
This module is part of a larger system that handles GitHub wiki operations. The `_resolve_wiki_url` method is crucial for ensuring that the wiki URLs are correctly formatted before any operations are performed on them. The tests provided here help verify that the method behaves as expected across different scenarios.

This documentation is intended for developers who need to understand or modify the testing suite for the `WikiPusher` class.