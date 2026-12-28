# Contributing to FIELD 13

This repository is an A0 hardware design prototype. Contributions that improve reproducibility, documentation, tests, and small well-scoped fixes are welcome.

1. Open an issue to discuss significant changes; describe the observed problem, expected behavior, and a reproducible example.
2. Work from the default branch in a separate branch. Keep changes focused and avoid committing generated output, local paths, credentials, or large data/model files.
3. Run the applicable local checks before opening a pull request:

```sh
python -m unittest discover -s tests/firmware -v
python -m compileall -q firmware
```

4. In the pull request, explain the change, what was tested, what remains unverified, and any implications for data, models, or third-party materials. Link to source references when appropriate.

For changes to CAD or electronics, document separate KiCad/FreeCAD verification and physical gates. The design is not fabrication-approved.

Do not treat experimental results as production guarantees. Preserve prior results and attribution rather than silently replacing them.
