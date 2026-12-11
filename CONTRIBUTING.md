# Contributing

Thanks for helping improve these packages.

## Before you start

- Search existing issues first. For a large change, open an issue to agree on the approach before writing code.
- Security problems go through private reporting, not issues. See [SECURITY.md](SECURITY.md).

## Development

```sh
git clone https://github.com/vjymisal0/<repo>.git
cd <repo>
npm ci
npm test
```

Run `npm run build` and `npm run typecheck` as well when the package has them.

## Pull requests

- Keep each pull request to one change, with tests for new behavior and bug fixes.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`.
- Sign off your commits (`git commit -s`) to certify the [Developer Certificate of Origin](https://developercertificate.org/).
- Update the README and `CHANGELOG.md` when behavior changes.
- Do not bump the version; releases are cut by the maintainer.

By contributing, you agree that your contributions are licensed under the repository's MIT license.
