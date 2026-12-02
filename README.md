# WsprryPico operator handbook

[Read the handbook](https://wsprrypico.readthedocs.io/en/devel/) for Raspberry Pi Pico 2 W hardware, firmware installation, station configuration, scheduling, and recovery. The [firmware and engineering repository](https://github.com/WsprryPi/WsprryPico) contains the transmitter source and downloadable releases.

## Build locally

From the repository root, run:

```sh
git submodule update --init --depth 1 firmware-source
python3 -m venv docs/.venv
docs/.venv/bin/python -m pip install -r docs/requirements.txt
make -C docs html
docs/.venv/bin/python tests/test_image_delivery.py
```

Open `docs/_build/html/index.html`. Sphinx validates the firmware’s contextual help links against the generated pages. The `firmware-source` submodule selects the exact firmware revision used for those checks.

## Versions and attribution

Use `devel` for handbook changes. For a release handbook, tag the reviewed documentation commit with the matching firmware version. Set `recommended_firmware_version` in `docs/conf.py` when changing the release recommended by the installation guide. GitHub Actions builds the HTML artifact for branches and tags. Read the Docs hosts the public manual.

The handbook source was moved from [WsprryPico at 0a819dfb](https://github.com/WsprryPi/WsprryPico/tree/0a819dfb3d39b2fe0f3be24811835fcde8fcaef6/docs). Original contributions use the [MIT license](LICENSE.md). See the [third-party notices](THIRD_PARTY_NOTICES.md) for artwork and adapted material.
