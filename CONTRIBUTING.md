# Contributing to sofamyroom

Thanks for your interest in sofamyroom.

## Reporting problems

Open an issue at https://github.com/robaru/sofamyroom/issues and include:

- your operating system and whether you use the command-line tool or the MATLAB MEX file,
- the room setup file (or MATLAB struct) that triggers the problem,
- the SOFA file you used, if the problem involves HRTFs,
- the full output printed by sofamyroom.

## Asking for help

Questions about usage are welcome as GitHub issues too. Please read the
documentation at https://robaru.github.io/sofamyroom first.

## Proposing changes

1. Fork the repository and create a branch from `develop`.
2. Build with CMake (see the README) and make sure `unittest` still passes.
3. Keep the C code warning-free under `-Wall -Wextra`.
4. For the Python package: `pip install -e ".[tests]"`, then `ruff check python tests` and `pytest` must pass. Python code follows the numpy docstring style (configured in `pyproject.toml`).
5. Open a pull request against `develop` describing what changed and why.

Changes that alter the simulated output must be opt-in options that default to the previous behaviour, so that published results stay reproducible.

## Branches

- `master` holds the released code. It is protected: it only changes through
  a pull request whose CI checks pass, and its history stays linear.
- `develop` collects the work for the next release. Pull requests target
  `develop`.

## Releasing (maintainers)

Versions follow [Semantic Versioning](https://semver.org/) and are listed in
`HISTORY.rst`. The version number lives only in `src/build.h`
(`SOFAMYROOM_VERSION`); the Python package reads it from there.

1. Bring `develop` up to date with `master`:

   ```
   git fetch origin
   git checkout develop
   git rebase origin/master
   ```

2. Set the new version in `src/build.h` and add a section to `HISTORY.rst`
   (Added, Changed, Fixed, Removed). Commit both:
   `git commit -am "release: X.Y.Z"`.
3. Check locally: the CMake build and `ctest`, the sample output md5 (see
   `CLAUDE.md`), `pytest`, `ruff check python tests examples` and the strict
   Sphinx build.
4. Optional dry run: Actions -> python -> Run workflow on `develop` with
   "Upload the wheels to TestPyPI" ticked.
5. Push and open one pull request into `master`:

   ```
   git push --force-with-lease origin develop
   gh pr create --base master --head develop --title "Release X.Y.Z"
   ```

6. When CI is green, merge with **Rebase and merge** (`gh pr merge --rebase`).
7. Tag the merged commit on `master` and push the tag. The tag starts the
   `python` workflow, which uploads the wheels to PyPI:

   ```
   git checkout master
   git pull origin master
   git tag -a vX.Y.Z -m "sofamyroom X.Y.Z"
   git push origin vX.Y.Z
   ```

8. Rebase `develop` onto `master` again (the rebase merge gave the commits
   new hashes): `git checkout develop && git rebase master && git push
   --force-with-lease origin develop`.

By contributing you agree that your contribution is released under the
EUPL-1.2 licence of this project (see `LICENSE.txt`).
