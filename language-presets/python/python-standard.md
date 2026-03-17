# AI Engineering Standards - Python Standard

## Code Standards for Scripting/AI Tooling (Clean Code, Type Hinting)

This repository defines standards for Python development, focusing on scripting, AI tooling, and data processing applications. Standards ensure clean, type-safe, and maintainable code.

### 1. Core Principles
- **Clean Code**: Follow PEP 8, prioritize readability and simplicity.
- **Type Hinting**: Use type annotations for all functions and variables.
- **Modular Design**: Separate concerns into functions, classes, and modules.

### 2. File Structure
```
project/
├── src/                 # Main source code
│   ├── __init__.py
│   ├── main.py
│   └── modules/
├── tests/               # Unit tests
├── scripts/             # Utility scripts
├── requirements.txt     # Dependencies
├── pyproject.toml       # Project configuration
└── README.md
```

### 3. Naming Conventions
- **Modules**: lowercase_with_underscores (e.g., `data_processor.py`)
- **Classes**: PascalCase (e.g., `DataProcessor`)
- **Functions/Methods**: snake_case (e.g., `process_data()`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RETRIES`)
- **Variables**: snake_case (e.g., `user_input`)

### 4. Type Hinting Best Practices
- **Function Signatures**: Always include return types and parameter types
- **Complex Types**: Use `typing` module for generics, unions, etc.
- **Optional Types**: Use `Optional[T]` for nullable values
- **Custom Types**: Define type aliases for complex structures

### 5. Code Style
- **PEP 8 Compliance**: Use 4 spaces for indentation, max 79 characters per line
- **Imports**: Group imports (standard library, third-party, local)
- **Docstrings**: Use Google/NumPy style docstrings for all public functions
- **Error Handling**: Use specific exceptions, avoid bare `except`

### 6. Testing Standards
- **Unit Tests**: Use `pytest` framework
- **Coverage**: Aim for 80%+ coverage with `coverage.py`
- **Test Files**: Name as `test_*.py`, place in `tests/` directory

### 7. Performance Considerations
- **Efficient Data Structures**: Use appropriate collections (lists, dicts, sets)
- **Memory Management**: Avoid unnecessary copies, use generators for large data
- **Profiling**: Use `cProfile` or `line_profiler` for optimization

### 8. AI Tooling Specifics
- **Data Processing**: Use pandas/numpy for structured data
- **ML Pipelines**: Follow scikit-learn patterns for consistency
- **Logging**: Use `logging` module with appropriate levels

### 9. Example Code Snippets

#### Function with Type Hints
```python
from typing import List, Optional

def process_user_data(users: List[dict], filter_active: bool = True) -> List[dict]:
    """
    Process user data with optional filtering.

    Args:
        users: List of user dictionaries
        filter_active: Whether to filter only active users

    Returns:
        Processed list of user dictionaries
    """
    processed = []
    for user in users:
        if not filter_active or user.get('active', False):
            processed.append({
                'id': user['id'],
                'name': user['name'].title(),
                'processed_at': datetime.now().isoformat()
            })
    return processed
```

#### Class with Type Annotations
```python
from typing import Dict, Any
import logging

logger = logging.getLogger(__name__)

class DataProcessor:
    """A class for processing various data formats."""

    def __init__(self, config: Dict[str, Any]) -> None:
        self.config = config
        self._validate_config()

    def _validate_config(self) -> None:
        """Validate configuration parameters."""
        required_keys = ['input_path', 'output_path']
        for key in required_keys:
            if key not in self.config:
                raise ValueError(f"Missing required config key: {key}")

    def process(self, data: Any) -> Any:
        """Process input data according to configuration."""
        try:
            # Processing logic here
            logger.info("Data processing completed successfully")
            return processed_data
        except Exception as e:
            logger.error(f"Processing failed: {e}")
            raise
```

### 10. Linting & Formatting
- **Black**: Use for code formatting
- **Flake8**: For linting and style checking
- **MyPy**: For static type checking
- **Pre-commit Hooks**: Enforce standards before commits

Following these standards ensures Python code that is readable, maintainable, and performant across scripting and AI tooling projects.