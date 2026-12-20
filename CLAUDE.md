# CLAUDE.md

sofamyroom: a shoebox room acoustics simulator (extension of Roomsim) that renders
binaural room impulse responses with SOFA HRTFs. Three front ends share one C core:
a command-line tool, a MATLAB MEX file, and the `pysofamyroom` Python package (ctypes).

## Layout

- `src/libroomsim/` — the simulation core (GPL-3.0); `source/capi.c` + `include/capi.h` is the C API used by Python
- `src/main.c`, `src/build.c` — CLI (`sofamyroom <setup.txt>`); `src/mexmain.c`, `src/make.m` — MATLAB MEX build
- `src/libmysofa/`, `src/libpocketfft/`, `src/libsfmt/`, `src/wavwriter/` — vendored third-party code, avoid editing
- `python/pysofamyroom/` — Python package (`roomsetup.py`, `vast.py`, `_native.py` loads the shared lib)
- `tests/` — pytest suite (incl. `test_cli_parity.py`, which compares against the CLI binary)
- `matlab/` — MATLAB helpers and the VAST dataset generator
- `src/docsrc/sphinx/` — Sphinx docs (the only docs system; C API pulled from header comments via hawkmoth)
- `data/` — sample setups; `MIT_KEMAR_normal_pinna.sofa` is downloaded, not tracked

## Commands

```bash
# C build + tests (from repo root)
cmake -S src -B build/cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build/cmake --parallel
ctest --test-dir build/cmake --output-on-failure
build/cmake/sofamyroom data/sampleroomsetup.txt   # writes output_receiver_*.wav

# Python
pip install -e ".[tests]"
ruff check python tests examples
pytest -q

# Docs
pip install -e ".[docs]"
sphinx-build -W --keep-going -b html src/docsrc/sphinx build/html
```

CI: `.github/workflows/python.yml` (tests, cibuildwheel, PyPI on `v*` tags) and
`.github/workflows/docs.yml` (Sphinx → GitHub Pages). Only 64-bit platforms are supported.

## Rules

- Commit after each completed step, one logical change per commit, with a short prefix (`build:`, `test:`, `docs:`, `fix:`, `ci:`). Pushing is the user's call.
- Work on `develop`; `master` is protected and only changes through a release pull request (rebase merge, then a `vX.Y.Z` tag, which uploads to PyPI). The version lives only in `src/build.h`; release steps are in `CONTRIBUTING.md`, changes in `HISTORY.rst`.
- Changes that alter simulated output must be opt-in options defaulting to the old behaviour. Check the default output stays byte-identical (md5 of `output_receiver_0.wav` from `data/sampleroomsetup.txt`) and document new options in `src/docsrc/sphinx/README.md` / `src/docsrc/sphinx/vignettes/params.rst`.
- Keep C code warning-free under `-Wall -Wextra`. Python follows ruff config in `pyproject.toml` (numpy docstrings, line length 79).
