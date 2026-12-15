# Contributing

## Setup
```bash
flutter pub get
```
See the README for backend and environment configuration.

## Workflow
1. Branch from `main` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`, `test/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
```bash
flutter analyze
flutter test
```
4. Open a pull request into `main` using the template. CI must pass and review comments (including CodeRabbit's) should be addressed before merging.

## Tests
- Tests are in `test/` and run with `flutter test`.
- Add or update a test for every bug fix and new feature.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
