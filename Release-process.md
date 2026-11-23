1. Updated all places where the `X.Y.Z` version number is set (Cargo.toml, pakaging, CHANCELOG.md, CI scripts) and create a PR.
   - remember that rustls-ossl has its own version
2. Run `./misc/release.sh X.Y.Z` to ensure everything works as expected
   1. Run `cargo login` and `cargo publish --workspace --dry-run` to check all is in order for pushing to crates.io
3. Merge the PR once all tests pass
   1. Ensure to rebase on origin/main branch after fetching it, as github sometimes changes commits when rebase-merging
4. Run `./misc/release.sh -s X.Y.Z` to create tarballs and sign them
5. Run `git push --tags origin vX.Y.Z`
6. Draft and publish release in gihub, attach the files generated in step 4
7. Run `cargo publish --workspace` to push the released code to crates.io