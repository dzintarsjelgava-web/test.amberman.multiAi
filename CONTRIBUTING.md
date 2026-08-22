# Contributing to test.amberman.multiAi

Thank you for your interest in contributing to this multi-AI experiments repository! This guide will help you get started.

## Getting Started

### Prerequisites
- Python 3.8+
- SQLAlchemy with async support
- Git

### Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/dzintarsjelgava-web/test.amberman.multiAi.git
   cd test.amberman.multiAi
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt  # For development tools
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

## How to Contribute

### 1. Report Bugs
Found a bug? Please open an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs. actual behavior
- Your environment (Python version, OS, etc.)

### 2. Suggest Enhancements
Have an idea? Open an issue labeled "enhancement" with:
- Clear description of the proposed feature
- Use cases and benefits
- Possible implementation approach (if you have ideas)

### 3. Add Prompts
The `prompts/` directory contains AI prompt templates. To add a new prompt:

1. Create a new markdown file: `prompts/your-prompt-name.md`
2. Follow the template structure (see existing prompts for reference)
3. Include:
   - Clear role definition
   - Task description with placeholder variables (e.g., `[PLACEHOLDER]`)
   - Input/output format specifications
   - Language preferences (Latvian or English)
4. Update the README.md to reference your new prompt
5. Submit a pull request with a description of the prompt's purpose

### 4. Improve Database Models & Migrations
To modify the database schema:

1. Create a new migration:
   ```bash
   alembic revision --autogenerate -m "description of changes"
   ```

2. Review the generated migration in `migrations/versions/`

3. Update the models in `app/models/` accordingly

4. Test the migration:
   ```bash
   alembic upgrade head
   alembic downgrade -1
   alembic upgrade head
   ```

5. Submit a pull request with the migration files and model changes

### 5. Code Contributions

#### Branch Naming
- Feature: `feature/short-description`
- Bug fix: `fix/short-description`
- Documentation: `docs/short-description`

#### Commit Messages
Follow conventional commits format:
```
type(scope): subject

description

footer (references, breaking changes, etc.)
```

Examples:
- `feat(prompts): add customer feedback analyzer`
- `fix(migrations): resolve async engine initialization`
- `docs(readme): update setup instructions`

#### Code Style
- Use PEP 8 formatting
- Run a linter before submitting:
  ```bash
  flake8 app/
  black app/
  isort app/
  ```
- Add type hints where possible
- Write docstrings for functions and classes

#### Testing
- Write tests for new functionality
- Run the test suite before submitting:
  ```bash
  pytest
  ```
- Aim for >80% code coverage for critical paths

### 6. Documentation Updates
Help us improve documentation:
- Fix typos or unclear explanations
- Add usage examples
- Improve architecture documentation
- Translate documentation to other languages

## Pull Request Process

1. **Fork and create a feature branch**
   ```bash
   git checkout -b feature/your-feature
   ```

2. **Make your changes**
   - Commit with clear, atomic commits
   - Keep changes focused and manageable

3. **Test thoroughly**
   ```bash
   pytest
   flake8
   mypy app/  # If type checking is enabled
   ```

4. **Push to your fork**
   ```bash
   git push origin feature/your-feature
   ```

5. **Open a Pull Request**
   - Reference any related issues
   - Provide a clear description of changes
   - Include before/after examples if applicable
   - Ensure CI/CD checks pass

6. **Address Review Comments**
   - Respond to feedback promptly
   - Push new commits to address requested changes
   - Re-request review when ready

## Project Structure

```
test.amberman.multiAi/
├── app/                  # Application code
│   ├── models/          # SQLAlchemy models
│   ├── database.py      # Database configuration
│   └── ...
├── migrations/          # Alembic database migrations
├── prompts/             # AI prompt templates
├── tests/               # Test suite
├── requirements.txt     # Production dependencies
└── README.md            # Project documentation
```

## Additional Resources

- [SQLAlchemy Async Documentation](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Alembic Documentation](https://alembic.sqlalchemy.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/)

## Code of Conduct

We are committed to providing a welcoming and inspiring community for all. Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

- Open an issue with your question
- Tag it as "question" or "help needed"
- Community members and maintainers will help

## Recognition

Contributors will be recognized in:
- Project README.md
- Release notes for significant contributions
- GitHub's contributor graph

Thank you for making this project better! 🚀
