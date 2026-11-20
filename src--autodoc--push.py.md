# `src/autodoc/push.py`

## Overview
This Python module provides a class `WikiPusher` that facilitates the synchronization of generated documentation with a GitHub Wiki repository. The class includes methods for cloning, updating, and pushing documentation to the wiki, handling errors, and managing temporary directories.

## Classes & Types

### Class: `WikiPusher`
**Role**: Manages the process of uploading and syncing generated documentation with a GitHub Wiki repository.

**Constructors**: None

**Properties**: None

**Methods**:

1. **Method: `push`**
   - **Parameters**:
     - `repo_url` (str): The URL of the GitHub repository.
     - `docs_dir` (Path): The path to the directory containing the documentation files.
     - `commit_msg` (str, optional): The commit message for the push operation. Defaults to an auto-generated message.
     - `wiki_url` (str, optional): The URL of the GitHub Wiki repository. If not provided, it is derived from `repo_url`.
   - **Return Type**: None
   - **Exceptions**: Raises `FileNotFoundError` if the documentation directory does not exist, and `ValueError` if no markdown files are found.
   - **Behavior**: Clones the wiki repository, updates it with the provided documentation, and pushes the changes to the remote repository.

2. **Method: `_resolve_wiki_url`**
   - **Parameters**:
     - `repo_url` (str): The URL of the GitHub repository.
   - **Return Type**: str
   - **Behavior**: Derives the URL of the GitHub Wiki repository from the provided repository URL.

3. **Method: `_clone_repo`**
   - **Parameters**:
     - `url` (str): The URL of the repository to clone.
     - `dest` (Path): The destination directory where the repository will be cloned.
   - **Return Type**: bool
   - **Behavior**: Attempts to clone the repository and returns `True` if successful, otherwise `False`.

4. **Method: `_run_cmd`**
   - **Parameters**:
     - `cmd` (list[str]): The command to run.
     - `cwd` (Path): The working directory for the command.
   - **Return Type**: subprocess.CompletedProcess[str]
   - **Behavior**: Executes the provided command and returns the result. Raises a `RuntimeError` if the command fails.

## Functions
No standalone functions are defined in this module.

## Dependencies & Integration
The `WikiPusher` class depends on the `subprocess` module for executing shell commands and the `shutil` module for file operations. It also uses the `pathlib` module for handling file paths and the `datetime` module for generating commit messages.

## Examples & Notes
To use the `WikiPusher` class, create an instance and call the `push` method with the appropriate parameters:

```python
from pathlib import Path
from src.autodoc.push import WikiPusher

wiki_pusher = WikiPusher()
wiki_pusher.push(
    repo_url="https://github.com/user/project",
    docs_dir=Path("/path/to/docs"),
    commit_msg="Update documentation for release 1.0"
)
```

This module follows a clean architecture pattern, with the `WikiPusher` class encapsulating the logic for interacting with the GitHub Wiki repository. It handles errors gracefully and provides detailed logging for debugging purposes.