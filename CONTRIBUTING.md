# Contributing to Penetration Testing Automation Framework

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/yourusername/PenetrationTest_Project.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Commit your changes: `git commit -m "Add your feature"`
6. Push to your fork: `git push origin feature/your-feature-name`
7. Open a Pull Request

## Development Setup

See [ENVIRONMENT.md](ENVIRONMENT.md) for detailed setup instructions.

## Coding Standards

### Python (Backend)

- Follow PEP 8 style guide
- Use type hints where possible
- Write docstrings for all public functions and classes
- Maximum line length: 100 characters
- Use `black` for code formatting
- Use `pylint` or `flake8` for linting

### TypeScript/JavaScript (Frontend)

- Follow ESLint configuration
- Use TypeScript for type safety
- Use Prettier for code formatting

## Testing

- Write unit tests for all new features
- Ensure all tests pass before submitting PR
- Aim for >80% code coverage
- Run tests: `pytest` (backend) or `npm test` (frontend)

## Commit Messages

Use clear, descriptive commit messages:
- Use present tense ("Add feature" not "Added feature")
- Reference issue numbers when applicable: "Fix #123: Description"
- Keep first line under 50 characters
- Add detailed description if needed

## Pull Request Process

1. Update documentation if needed
2. Add tests for new features
3. Ensure all tests pass
4. Update CHANGELOG.md if applicable
5. Request review from maintainers
6. Address review comments

## Security Considerations

- Never commit sensitive data (API keys, passwords, tokens)
- Redact sensitive information in logs
- Follow ethical guidelines for security testing
- Report security vulnerabilities privately

## Questions?

Open an issue with the `question` label or contact the maintainers.


