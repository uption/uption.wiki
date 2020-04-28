Creating a new Uption release is automated with Github Actions CI workflow. To start the automated release process a new version tag (eg. `v1.x.y`) needs to be created. After this, CI pipeline will automatically create a Github Release and build installation packages.

## Tasks before creating a release

- Update version number in `Cargo.toml`.
- Update changelog entry in `CHANGELOG.md` for the new version.

## Tasks after creating a release

- Publish new version on [crates.io](crates.io). This step will be automated later. See [#51](https://github.com/uption/uption/issues/51).

## Publishing on crates.io
See instructions here: https://doc.rust-lang.org/cargo/reference/publishing.html

