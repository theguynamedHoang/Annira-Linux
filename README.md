# Description

Annira Linux is a Linux Distro based on Debian sid

Right now, Annira Linux will officialy be a OffV (Official Version) after Patch v1.10.

![Screenshot in a VM](docs/screenshot.png)

## Feature

- Based on: Debian sid/forky (After PatchV1.8)
- Ancmd (Annira commands prompt)
- ISO File: 1.8GB
- Ram usage: About 400mb of ram usage (running on a VM with 2GB of Ram)

## Hardware requirement

Reminder: ARM64 is NOT supported yet.

### Minimum requirement

- CPU: AMD64
- Ram: 1GB
- Disk: 15GB

### Recommended requirement

- CPU: 2 cores or more (AMD64)
- Ram: 4GB or higher
- Disk: 25GB or higher

## Download

Download the ISO file at: [Releases](https://github.com/theguynamedHoang/Annira-Linux/release)

Check the ISO file:

```bash
sha256sum -c SHA256SUMS
```

[Installation Guide](docs/INSTALLATION_GUIDE.md)

## Build from source

Yeah..., sorry but I didn't planning to making this but, if this repository reached 20 stars, I will show how to build it from source!

## Repository structure

```
annira-linux/
├── scripts/     # script build
├── config/      # cấu hình, danh sách package
├── overlay/     # file đè lên hệ thống
├── branding/    # logo, wallpaper
└── docs/        # tài liệu
```

## Contribution

See at: [CONTRIBUTING.md](CONTRIBUTING.md).
Reporting bug: [Issues](https://github.com/theguynamedHoang/Annira-Linux/issues) or "anrepotree@gmail.com"

## License

- Code: [GPL-3.0-or-later](LICENSE)
- Logo and Name: [TRADEMARK.md](TRADEMARK.md)
- Every packages take from Debian keep its own license

Annira Linux is based on [Debian](https://www.debian.org). And, Annira Linux is not a official product from Debian.
