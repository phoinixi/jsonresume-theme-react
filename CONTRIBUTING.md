# Contributing to jsonresume-theme-react

Thank you for considering contributing to jsonresume-theme-react! This document provides guidelines and instructions for contributing to this project.

## Code of Conduct

Please be respectful and considerate of others when contributing to this project. We expect all contributors to adhere to these principles.

## How to Contribute

### Reporting Bugs

If you find a bug, please create an issue with the following information:

- A clear and descriptive title
- Steps to reproduce the bug
- Expected behavior
- Actual behavior
- Any relevant screenshots
- Your environment (OS, browser, Node.js version, etc.)

### Suggesting Enhancements

If you have an idea for an enhancement, please create an issue with the following information:

- A clear and descriptive title
- A detailed description of the enhancement
- Any relevant mockups or examples
- Why this enhancement would be useful to most users

### Pull Requests

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature-name`)
3. Make your changes
4. Run the development server to test your changes
5. Commit your changes with descriptive commit messages
6. Push to your branch (`git push origin feature/your-feature-name`)
7. Open a pull request

## Development Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Create your resume.json in the root directory
4. Start the development server: `npm run dev -- --lang=en`

## Style Guidelines

- Follow the existing code style
- Use TypeScript for all new code
- Write descriptive comments for complex logic
- Use meaningful variable and function names
- Write clean, modular, and reusable code

## Testing

Currently, the project does not have automated tests. When submitting changes, please manually test your changes with different resume data and ensure they work as expected.

## Documentation

If you add new features or make significant changes, please update the README.md or other documentation as needed.

## Releases

Project maintainers will handle version updates and releases.

Thank you for your contributions!

## Releasing

After the intended version is committed to `main` and its checks pass, run the CI workflow manually from GitHub Actions with `release_version` set to the exact version in `package.json`. The release job rechecks the build and audit before publishing to npm through OIDC and creating a GitHub release. Normal commits do not publish packages.
