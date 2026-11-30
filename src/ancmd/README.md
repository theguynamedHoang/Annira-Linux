# Ancmd source

This directory contains the custom Ancmd scripts and help text used by Annira Linux. The files are covered by the repository's GPL-3.0-or-later license.

The current image layout installs `bin/ancmd` as `/usr/bin/ancmd` and `/anbin/ancmd`, places the scripts in `libexec/` under `/anbin/ancmd.d/`, and installs `share/ancmd.help` as `/etc/annira.conf.d/ancmd/ancmd.help`. The image links the helpers from `/usr/lib/ancmd/` to `/anbin/ancmd.d/`. `aninfo` and `anver` read release fields from `/etc/os-release`; the image must provide the `BUILD_TYPE`, `BUILD_VERSION`, `ANNIRA_ID`, and `ANNIRA_VERSION` values used by those commands.

This is source for the Ancmd component only; it is not the complete Annira ISO build system.
