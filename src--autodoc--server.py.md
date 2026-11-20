# `src/autodoc/server.py`

## Overview
This Python script sets up a local web server to serve AutoDoc documentation. It uses the `http.server` module to handle HTTP requests and serves a single-page application (SPA) for viewing documentation. The server also provides raw markdown files for direct access.

## Classes & Types

### Class `DocHandler`
This class extends `http.server.BaseHTTPRequestHandler` and handles HTTP GET requests for the documentation server.

#### Constructor
- **Parameters**:
  - None

#### Properties
- **docs_dir**: `Path` - The directory containing the documentation files.

#### Methods
- **do_GET(self)**
  - **Parameters**: None
  - **Return Type**: None
  - **Behavior**: Handles GET requests. Serves the HTML template for the SPA if the path is `/` or `/index.html`. Serves raw markdown files if the path starts with `/raw/`. Returns a 404 error for other paths.

- **log_message(self, format: str, *args: object)**
  - **Parameters**:
    - `format`: `str` - The log message format.
    - `*args`: `object` - Additional arguments for the log message.
  - **Return Type**: None
  - **Behavior**: Logs HTTP requests using Python's `logging` module.

### Class `CustomDocHandler`
This class extends `DocHandler` and is used to instantiate the server with the correct documentation directory.

#### Constructor
- **Parameters**:
  - None

#### Properties
- **docs_dir**: `Path` - The directory containing the documentation files.

#### Methods
- Inherits all methods from `DocHandler`.

## Functions

### Function `start_server(docs_dir: Path, host: str = "127.0.0.1", port: int = 8000)`
This function starts the local documentation server.

#### Parameters
- `docs_dir`: `Path` - The directory containing the documentation files.
- `host`: `str` (default: `"127.0.0.1"`) - The host address to bind the server to.
- `port`: `int` (default: `8000`) - The port number to bind the server to.

#### Return Type
- None

#### Behavior
- Validates the `docs_dir` and raises a `FileNotFoundError` if it does not exist.
- Creates a custom `CustomDocHandler` class with the specified `docs_dir`.
- Starts a `socketserver.TCPServer` to handle HTTP requests on the specified host and port.
- Prints the server URL and documentation directory.
- Runs the server indefinitely until interrupted by the user.

## Dependencies & Integration
The server relies on the following dependencies:
- `http.server` module for handling HTTP requests.
- `logging` module for logging HTTP requests.
- `socketserver` module for creating the server.
- `webbrowser` module for opening the server URL in a web browser (not shown in the code).

The server integrates with the documentation files located in the `docs_dir` directory. It serves the HTML template for the SPA and raw markdown files for direct access.

## Examples & Notes
To start the server, use the following command:
```bash
python src/autodoc/server.py /path/to/docs
```
This will start the server on `http://127.0.0.1:8000` and serve the documentation from the specified directory. The server will automatically open in your default web browser.

Key architectural patterns used include:
- **Single Page Application (SPA)**: The server serves a single HTML file that handles routing and content loading.
- **Directory Traversal Prevention**: The server prevents directory traversal attacks by validating the requested file paths.

Side effects include:
- Logging HTTP requests for debugging purposes.
- Opening the server URL in the default web browser when the server starts.