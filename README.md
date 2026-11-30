# Annira Linux

Annira Linux is an AMD64 Linux distribution based on Debian sid/forky.

![Annira Linux running in a virtual machine](docs/screenshot.png)

## Features

- Debian sid/forky base
- Ancmd, the Annira command-line tool
- AMD64 support (ARM64 is not currently supported)

## Hardware requirements

### Minimum

- AMD64 CPU
- 1 GB RAM
- 15 GB disk space

### Recommended

- 2 or more AMD64 CPU cores
- 4 GB RAM or more
- 25 GB disk space or more

## Download

Download the ISO from [GitHub Releases](https://github.com/theguynamedHoang/Annira-Linux/releases) and [`SHA256SUMS`](SHA256SUMS) from this repository. Put both files in the same directory, then verify the ISO with:

```bash
sha256sum -c SHA256SUMS
```

See the [installation guide](docs/INSTALLATION_GUIDE.md).

## Source code and building

The source for the custom Ancmd component is in [`src/ancmd`](src/ancmd/README.md). This repository does not currently include the scripts and configuration needed to reproduce the complete ISO, so it is not yet a full source build tree.

The generated `rootfs/`, `iso/`, and `iso.d/` directories are build outputs and are intentionally excluded from Git.

## Repository structure

```
annira-linux/
├── docs/                 # Installation and trademark documentation
├── src/ancmd/            # Ancmd source
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report bugs through [GitHub Issues](https://github.com/theguynamedHoang/Annira-Linux/issues) or email `anrepotree@gmail.com`.

## License

- Code: [GPL-3.0-or-later](LICENSE)
- Name and logo: [Trademark policy](docs/TRADEMARK.md)
- Third-party packages retain their own licenses.

Annira Linux is based on [Debian](https://www.debian.org), but it is not an official Debian product.
