# Versioning Policy

Voipano SDKs follow Semantic Versioning (SemVer): MAJOR.MINOR.PATCH.

- PATCH: Backward-compatible fixes, including security fixes.
- MINOR: Backward-compatible functionality.
- MAJOR: Breaking changes to the public SDK API or supported behavior.

A breaking change must be clearly described in the release notes.

SDK package versions are independent from the Voipano Public API version.

## Release requirements

- Relevant automated tests must pass.
- Dependency security checks must be reviewed.
- New versions must have an appropriate Git tag.
- Significant changes must be documented in CHANGELOG.md and release notes.
- A Git commit does not necessarily represent a new package release.
- Published package versions must never be silently replaced.

Dependabot pull requests require review before merging.

## Python release process

The main branch uses python-semantic-release with Conventional Commits.

- fix: triggers a patch release.
- feat: triggers a minor release.
- Explicit breaking changes may trigger a major release.
- Documentation and maintenance commits do not normally trigger a release.

The publishing workflow creates qualifying version tags, validates
release distributions, and publishes to PyPI using Trusted Publishing.

Package: voipano

The package version in pyproject.toml and the SDK version variable
must remain synchronized.

CHANGELOG.md must reflect the published version history.
