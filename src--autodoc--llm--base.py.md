# `src/autodoc/llm/base.py`

## Overview
This file defines the base interface for LLM (Large Language Model) backends, providing a standardized way to interact with both local and cloud-based language models. It includes an abstract base class `BaseLLMBackend` and a data class `LLMResponse` to handle responses from these models.

## Classes & Types

### `LLMResponse`
- **Role**: Represents a standardized response from an LLM call.
- **Properties**:
  - `content` (str): The generated text content from the model.
  - `tokens_used` (int): The number of tokens used in generating the response.
  - `model` (str): The name of the model used to generate the response.
- **Example Usage**:
  ```python
  response = LLMResponse(content="Hello, world!", tokens_used=5, model="gpt-3.5-turbo")
  ```

### `BaseLLMBackend`
- **Role**: Abstract base class for LLM backends, providing methods to generate completions and check connections.
- **Methods**:
  - `generate(system_prompt: str, user_prompt: str) -> LLMResponse`: Generates a completion for the provided system and user prompts.
    - **Parameters**:
      - `system_prompt` (str): The system prompt guiding the model.
      - `user_prompt` (str): The user prompt to which the model should respond.
    - **Return Type**: `LLMResponse`
    - **Exceptions**: Raises `NotImplementedError` if not implemented by a subclass.
  - `check_connection() -> bool`: Checks if the backend is reachable and ready.
    - **Return Type**: `bool`
    - **Exceptions**: Raises `NotImplementedError` if not implemented by a subclass.
  - `get_model_name() -> str`: Returns the name of the model currently in use.
    - **Return Type**: `str`
    - **Exceptions**: Raises `NotImplementedError` if not implemented by a subclass.

## Functions

No standalone functions are defined in this file.

## Dependencies & Integration

This module does not explicitly depend on any external libraries or modules. However, it is designed to be integrated with any LLM backend that implements the `BaseLLMBackend` interface.

## Examples & Notes

To use this module, you would typically create a subclass of `BaseLLMBackend` that implements the required methods for your specific LLM backend. For example:

```python
class MyLLMBackend(BaseLLMBackend):
    def generate(self, system_prompt: str, user_prompt: str) -> LLMResponse:
        # Implementation to generate a response
        pass

    def check_connection(self) -> bool:
        # Implementation to check connection
        pass

    def get_model_name(self) -> str:
        # Implementation to get model name
        pass
```

This architecture allows for easy integration and extension of LLM functionality in various applications.