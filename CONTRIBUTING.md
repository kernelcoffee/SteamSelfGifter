# Contributing to SteamSelfGifter

Thank you for considering contributing to SteamSelfGifter!

The maintainer builds this project with [Conclave](https://github.com/kernelcoffee/Conclave), a Claude Code agent team that plans, reviews and tests every change against the project's conventions. You do not need it to contribute: a pull request written by hand is reviewed the same way.

## Getting Started

1. Fork the repository
2. Clone your fork
3. Set up a development environment (see Development Setup below)
4. Create a feature branch
5. Make your changes
6. Submit a pull request

## Development Setup

- [Run SteamSelfGifter from source](docs/how-to/run-from-source.md): the
  backend and the frontend with auto-reload, on the host or in containers.
- [Run the tests](docs/how-to/run-the-tests.md): the commands to run before
  you open a pull request.
- [Create a database migration](docs/how-to/create-a-database-migration.md):
  needed for every model change.
- [Deployment reference](docs/reference/deployment.md): where the database and
  the log file are, in a container and when run from source.

## Guidelines

### Code Style

- **Python**: Follow PEP 8, use type hints
- **TypeScript**: Use strict mode, define interfaces

### Pull Requests

- One feature/fix per PR
- Include tests for new functionality
- Update documentation if needed
- Keep commits focused and well-described

### Commit Messages

Use clear, descriptive commit messages:
```
Add safety check toggle to settings page
Fix timezone handling in giveaway end times
Update API documentation for new endpoints
```

## Testing

Run the checks of [Run the tests](docs/how-to/run-the-tests.md) before you
open a pull request.

## Reporting Issues

- Check existing issues first
- Include reproduction steps
- Provide environment details (OS, Python/Node version)

## Security

If you find a security vulnerability, please email the maintainer directly instead of opening a public issue.

## Questions?

Open an issue for questions or discussion.
