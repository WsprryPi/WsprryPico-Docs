# WsprryPico documentation

This repository contains the source for the [WsprryPico](https://github.com/WsprryPi/WsprryPico) operator handbook. Read the handbook for your firmware version on Read the Docs:

- [Release handbook — v1.0.0-rc.4](https://wsprrypico.readthedocs.io/en/v1.0.0-rc.4/)
- [Development handbook — devel](https://wsprrypico.readthedocs.io/en/devel/)

## For writers and developers

Edit the Markdown files under `docs/` on the `devel` branch. To build and test the handbook locally, run these commands from the repository root.

```sh
git submodule update --init --depth 1 firmware-source
python3 -m venv docs/.venv
docs/.venv/bin/python -m pip install -r docs/requirements.txt
make -C docs html
docs/.venv/bin/python tests/test_image_delivery.py
```

Open `docs/_build/html/index.html` to preview your changes. The build checks the pinned firmware’s help links against the rendered pages. See the [contribution guidelines](CONTRIBUTING.md) before submitting changes.

Original contributions use the [MIT license](LICENSE.md). Artwork and adapted material are covered in the [third-party notices](THIRD_PARTY_NOTICES.md).
