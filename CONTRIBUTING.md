# Contributing to Sight

Thank you for your interest in contributing to **Sight**! Bug reports, improvements, tests, and documentation updates are welcome.

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Sight.git
   cd Sight
   ```
2. Make your changes on a new branch from `main`.
3. Open `Package.swift` in Xcode on macOS 13+ or build with Swift Package Manager.
4. Verify before opening a pull request:
   ```bash
   swift build && swift test
   ```

## Pull Request Guidelines

- Keep changes focused and well-tested.
- Never commit secrets, API keys, `.env` files, or personal credentials.
- Update `README.md` if you add features or change setup steps.
- Use the [Issue Templates](https://github.com/Avyakta-1/Sight/issues/new/choose) for bug reports and feature requests.
