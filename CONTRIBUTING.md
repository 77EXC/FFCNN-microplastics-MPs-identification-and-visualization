# Contributing to FFCNN Raman MPs

Thank you for your interest in contributing!

## Ways to Contribute

- Report bugs
- Suggest new features
- Improve documentation
- Submit pull requests

## Development Setup

```bash
# Clone repository
git clone https://github.com/77EXC/ffcnn-raman-MPs.git
cd ffcnn-raman-MPs

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install in development mode
pip install -e .
```

## Code Style

We use:
- **Black** for code formatting
- **isort** for import sorting
- **Flake8** for linting

```bash
# Format code
black .
isort .

# Run linter
flake8 .
```

## Testing

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_model.py

# Run with coverage
pytest --cov=src tests/
```

## Submitting Pull Requests

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit pull request

## License

By contributing, you agree that your contributions will be licensed under the MIT License.