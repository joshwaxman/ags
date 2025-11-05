# Development Guidelines

## Programming Language

All coding in this project should be done in **modern Python** (Python 3.10+).

## Modern Python Standards

### Language Features
- Use **type hints** for function parameters and return values
- Leverage **dataclasses** for data structures
- Use **f-strings** for string formatting
- Employ **pathlib** instead of os.path for file operations
- Use **match/case** statements (Python 3.10+) where appropriate
- Prefer **context managers** (with statements) for resource management

### Code Style
- Follow **PEP 8** style guidelines
- Use **meaningful variable names** and clear function signatures
- Write **docstrings** for modules, classes, and functions
- Keep functions focused and modular

### Best Practices
- Use **list/dict/set comprehensions** over traditional loops when readable
- Prefer **built-in functions** and standard library over custom implementations
- Handle exceptions appropriately with specific exception types
- Use **async/await** for asynchronous operations when needed
- Employ **generators** for memory-efficient iteration

### Modern Python Tools
- Consider using type checkers like **mypy** or **pyright**
- Format code with **black** or **ruff**
- Use **pytest** for testing
- Manage dependencies with modern tools like **poetry** or **uv**

## Code Quality
- Write clean, maintainable, and well-documented code
- Prioritize readability and simplicity
- Add comments only when the code's intent isn't clear from the implementation itself
