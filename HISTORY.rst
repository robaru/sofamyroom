=======
History
=======

sofamyroom follows `Semantic Versioning <https://semver.org/>`_. Before 1.0.0
any release may change the interface. Changes that alter the simulated output
are opt-in options that keep the previous result by default.

0.2.0 (2026-11-27)
------------------

Added
^^^^^
* Python package ``pysofamyroom``: dataclasses that mirror the setup file
  (``Setup``, ``Room``, ``Options``, ``Source``, ``Receiver``),
  ``read_setup()``, ``simulate()`` returning NumPy arrays, wheels for Linux,
  macOS and Windows.
* ``pysofamyroom.vast``: Python port of the VAST generator, with several
  rooms and receiver positions per dataset, MATLAB-compatible ``.mat`` output
  and parallel worker processes.
* Embeddable C API (``capi.h``) and a shared library, used by the Python
  package.
* ``options.seed`` to control the random generator of the diffuse tail.
* Receiver option ``delay=1`` applies the per-ear delay stored in the SOFA
  file (``Data.Delay``); off by default.
* Unit tests runnable with ``ctest``; Python tests check bit-identity with
  the command-line output.
* Sphinx documentation on GitHub Pages, with a C API reference built from the
  header comments.
* ``CITATION.cff``, ``CONTRIBUTING.md``, ``THIRD_PARTY_LICENSES.md``,
  ``HISTORY.rst``.
* GitHub Actions for tests, wheels, PyPI upload and the documentation.

Changed
^^^^^^^
* FFTW replaced by the vendored PocketFFT; ``libmysofa`` 1.3.5 compiled from
  vendored sources. zlib is the only system dependency and the prebuilt
  archives are gone. The sample output is bit-identical.
* Builds natively on Apple Silicon.
* Faster convolution: the inner loops of ``Conv()`` and ``FIRfilter()`` are
  vectorised by the compiler.
* The WAVE writer was rewritten under EUPL-1.2.
* Licence headers of the Roomsim-derived files restored (GPL-3.0-or-later);
  the compiled program and the wheel are ``EUPL-1.2 AND GPL-3.0-or-later``.
* ``readsetup`` (MATLAB) runs the setup file from its own path.
* The surface absorption printed in the log is the coefficient the user gave.
* The version number lives only in ``src/build.h``.

Fixed
^^^^^
* WAVE scratch buffer sized from the receiver with the most channels instead
  of receiver 0 (buffer overflow).
* Sensor cache matched SOFA receivers by prefix, so ``SOFA x.sofa interp=1``
  reused a cached ``SOFA x.sofa``.
* Fatal errors no longer wait for a key press.
* Messages and file names use ``snprintf`` instead of ``sprintf`` into fixed
  buffers.
* Failed memory allocations stop with a message instead of crashing.
* Absorption and diffusion coefficients outside [0, 1] are rejected.
* Quoted SOFA paths are accepted and missing files give a clear error.
* ``data/materials.mat``, needed by ``selectabsorption.m``, was missing.
* The build is free of ``-Wall -Wextra`` warnings.

Removed
^^^^^^^
* ``options.subsampleaccuracy`` and ``options.highpasscutoff`` are no longer
  required; they had no effect and are still accepted.
* Doxygen documentation and the HTML pages in ``docs/``.

0.1.0 (2024-09-27)
------------------

The simulator before the 2026 maintenance (commit ``5fe3187``): the C core
derived from Roomsim with SOFA receivers, the command-line tool, the MATLAB MEX
file and the MATLAB VAST generator. The code reported its version as
``1.0.0a``; it was numbered 0.1.0 afterwards.
