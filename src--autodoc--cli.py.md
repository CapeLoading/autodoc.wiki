# AutoDoc: Documentation Generator for Python Projects

AutoDoc is a command-line tool designed to generate and update documentation for Python projects using AI models. It supports both Markdown and GitHub Wiki output formats and can be easily integrated into development workflows.

## Installation

To install AutoDoc, you can use pip:

```bash
pip install autodoc
```

## Usage

AutoDoc provides several commands to generate, update, and serve documentation. Below are the detailed descriptions of each command.

### Generate Documentation

To generate documentation for a project, use the `generate` command:

```bash
autodoc generate <project_path>
```

- **`<project_path>`**: The path to the root directory of your Python project.

#### Optional Arguments

- **`--output` or `-o`**: Specify the output directory for the generated documentation.
- **`--backend` or `-b`**: Specify the backend to use for generating documentation (e.g., `ollama`, `openai`).
- **`--model` or `-m`**: Specify the model name to use for generating documentation.
- **`--api-key`**: Specify the API key for the backend.
- **`--api-base`**: Specify the API base URL for the backend.
- **`--config` or `-c`**: Specify the path to the `autodoc.yaml` configuration file.
- **`--force`**: Force full re-generation of documentation.
- **`--verbose` or `-v`**: Enable verbose output.

### Update Documentation

To update documentation for changed files only, use the `update` command:

```bash
autodoc update <project_path>
```

- **`<project_path>`**: The path to the root directory of your Python project.

#### Optional Arguments

- **`--output` or `-o`**: Specify the output directory for the generated documentation.
- **`--backend` or `-b`**: Specify the backend to use for generating documentation (e.g., `ollama`, `openai`).
- **`--model` or `-m`**: Specify the model name to use for generating documentation.
- **`--api-key`**: Specify the API key for the backend.
- **`--api-base`**: Specify the API base URL for the backend.
- **`--config` or `-c`**: Specify the path to the `autodoc.yaml` configuration file.
- **`--force`**: Force full re-generation of documentation.
- **`--verbose` or `-v`**: Enable verbose output.

### Push Documentation to GitHub Wiki

To push generated documentation to a GitHub Wiki, use the `push` command:

```bash
autodoc push [--repo <repo_url>] [--wiki-url <wiki_url>] [--docs-dir <docs_dir>] [--message <commit_message>]
```

- **`--repo`**: The GitHub repository URL.
- **`--wiki-url`**: The direct wiki git URL (overrides `--repo`).
- **`--docs-dir` or `-d`**: The path to the generated docs directory (default: `docs`).
- **`--message` or `-m`**: The commit message.

### Serve Documentation Locally

To serve documentation locally in a web browser, use the `serve` command:

```bash
autodoc serve [--docs-dir <docs_dir>] [--port <port>] [--host <host>]
```

- **`--docs-dir` or `-d`**: The path to the generated docs directory (default: `docs`).
- **`--port` or `-p`**: The port to serve on (default: 8000).
- **`--host` or `-h`**: The host to bind (default: 127.0.0.1).

## Configuration

AutoDoc uses a configuration file named `autodoc.yaml` to customize its behavior. Below is an example configuration file:

```yaml
project_path: ./path/to/project
output_dir: ./docs
backend: ollama
model: gpt-3.5-turbo
api_key: your_api_key
api_base: your_api_base
exclude:
  - tests/**
  - docs/**
max_file_size: 10000
context_limit: 4096
output_format: markdown
```

- **`project_path`**: The path to the root directory of your Python project.
- **`output_dir`**: The output directory for the generated documentation.
- **`backend`**: The backend to use for generating documentation (e.g., `ollama`, `openai`).
- **`model`**: The model name to use for generating documentation.
- **`api_key`**: The API key for the backend.
- **`api_base`**: The API base URL for the backend.
- **`exclude`**: A list of patterns to exclude from documentation generation.
- **`max_file_size`**: The maximum file size (in bytes) to include in documentation generation.
- **`context_limit`**: The context limit for the AI model.
- **`output_format`**: The output format for the generated documentation (e.g., `markdown`, `wiki`).

## Example Workflow

1. **Generate Documentation**:
   ```bash
   autodoc generate ./path/to/project --output ./docs
   ```

2. **Update Documentation**:
   ```bash
   autodoc update ./path/to/project --output ./docs
   ```

3. **Push Documentation to GitHub Wiki**:
   ```bash
   autodoc push --repo https://github.com/username/repo.git --docs-dir ./docs --message "Update documentation"
   ```

4. **Serve Documentation Locally**:
   ```bash
   autodoc serve --docs-dir ./docs --port 8080 --host 0.0.0.0
   ```

## Contributing

Contributions to AutoDoc are welcome! Please fork the repository and submit a pull request.

## License

AutoDoc is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

## Contact

For any questions or feedback, please contact the maintainers at [support@autodoc.com](mailto:support@autodoc.com).