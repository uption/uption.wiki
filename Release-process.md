# New release
Creating a new Uption release is partly automated with CI pipeline. To start the automated release process, version number in `Cargo.toml` needs to be updated and a new version tag (eg. `v1.x.y`) needs to be created. After this, CI pipeline will automatically create a Github Release and build installation packages.

## Tasks after creating a release

- Update changelog in [Releases](https://github.com/uption/uption/releases). This step will be automated later. See [#50](https://github.com/uption/uption/issues/50).
- Publish new version on [crates.io](crates.io). This step will be automated later. See [#51](https://github.com/uption/uption/issues/51).

## Publishing on crates.io
See instructions here: https://doc.rust-lang.org/cargo/reference/publishing.html

