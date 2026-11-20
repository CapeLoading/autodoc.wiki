# AutoDoc

**AutoDoc** is an intelligent, multi-language automatic code documentation generator powered by local or cloud LLMs. It works bottom-up like a tree, analyzing module dependencies, documenting leaf files first, and injecting their summaries as context when documenting parent files. This allows powerful models running on modest hardware to generate deep, coherent documentation without exceeding context limits. It supports exporting directly as a GitHub Wiki and pushing updates automatically via git.

## Key Features

- **Multi-Language Support**: Powered by [tree-sitter](https://tree-sitter.github.io/tree-sitter/), supporting Python, JavaScript, TypeScript, TSX, C, C++, Java, Go, Rust, Ruby, PHP, HTML, CSS, SQL, and more.
- **8GB VRAM Optimized**: Built specifically to excel with local 7B–8B models like `qwen2.5-coder:7b` via **Ollama**.
- **Cloud / OpenAI-Compatible**: Switch seamlessly to OpenAI, Groq, Mistral, Together, or any custom API endpoint.
- **Bottom-Up Tree Architecture**: Documents dependencies first and passes child summaries up to parent modules, ensuring high context relevance.
- **GitHub Wiki & Cross-Links**: Generates standard flat GitHub Wiki files with internal `[[wiki-links]]`, clickable `_Sidebar.md`, and Mermaid dependency charts.
- **One-Command Push**: Push the documentation straight to your project's GitHub Wiki with `autodoc push`.
- **Incremental Updates**: `autodoc update` hashes files and selectively re-generates documentation only for modified files and their dependents.

## Linux Installation (Arch, Debian, Ubuntu)

AutoDoc supports all major Linux distributions out of the box, compliant with modern PEP 668 policies (`externally-managed-environment`).

### Automated 1-Step Install (Recommended)
```bash
cd autodoc
./install.sh
```
This script auto-detects your distro (Arch, Debian, Ubuntu, Fedora), verifies required system packages, sets up an isolated virtual environment, and symlinks `autodoc` into `~/.local/bin/`.

### Distribution-Specific Setup

#### Arch Linux / Manjaro
```bash
sudo pacman -S --needed python python-pip git python-pipx
pipx install /path/to/autodoc
```

#### Debian / Ubuntu
```bash
sudo apt update && sudo apt install -y python3 python3-pip python3-venv git pipx
pipx ensurepath
pipx install /path/to/autodoc
```

*(See [INSTALL.md](INSTALL.md) for complete manual virtualenv setup and GPU configuration instructions).*

## Quick Start

### 1. Local LLM (Ollama)

Make sure [Ollama](https://ollama.ai) is running and pull the recommended 7B coder model:
```bash
ollama serve
ollama pull qwen2.5-coder:7b
```

Generate wiki documentation for your project:
```bash
autodoc generate /path/to/my-project
```

### 2. Cloud API (OpenAI / Groq)

Using OpenAI:
```bash
export OPENAI_API_KEY="sk-..."
autodoc generate /path/to/my-project --backend openai --model gpt-4o-mini
```

Using Groq (fast & cheap):
```bash
export OPENAI_API_KEY="gsk_..."
export OPENAI_API_BASE="https://api.groq.com/openai/v1"
autodoc generate /path/to/my-project --backend openai --model llama-3.1-70b-versatile
```

## CLI Commands

### 1. `generate` (Full Documentation)
```bash
autodoc generate <project_path> [OPTIONS]
```
Options:
- `-o, --output DIR`: Output directory (default: `docs` inside project).
- `-b, --backend [ollama|openai]`: LLM backend (default: `ollama`).
- `-m, --model TEXT`: Model name (default: `qwen2.5-coder:7b` for ollama, `gpt-4o-mini` for openai).
- `--format [wiki|flat]`: Output format (default: `wiki` for GitHub Wiki, or `flat` for nested folders).
- `--context-limit INT`: Max context tokens (default: `4096`).
- `--exclude TEXT`: Glob patterns to ignore.
- `-v, --verbose`: Enable debug logs.

### 2. `update` (Incremental Re-generation)
Only re-documents files that changed since the last run, plus any parent modules that import them!
```bash
autodoc update <project_path>
```
Options:
- `--force`: Force full re-generation.

### 3. `push` (Push to GitHub Wiki)
Synchronizes the generated documentation with your GitHub Wiki repository:
```bash
autodoc push --repo https://github.com/username/my-project --docs-dir docs
```

### 4. `serve` (Local Web Viewer)
Preview your generated documentation in a local web browser with active sidebar navigation, cross-links, and Mermaid charts:
```bash
autodoc serve docs
# or custom port
autodoc serve docs --port 8080
```

## ⚙️ Configuration (`autodoc.yaml`)

You can create an `autodoc.yaml` file in the root of your project:

```yaml
backend: ollama
model: qwen2.5-coder:7b
output_dir: docs
output_format: wiki
context_limit: 4096
max_file_size: 50000

exclude:
  - "node_modules/**"
  - "__pycache__/**"
  - ".git/**"
  - "*.min.js"
  - "dist/**"
```

## Testing

```bash
pytest tests/ -v
```

This tool has been built with the help of antigravity.