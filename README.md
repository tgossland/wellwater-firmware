# WellWater firmware: releases

Built firmware for WellWater well-monitoring nodes (ESP32). This repo holds
release artifacts only; it is not the source repository and contains no
source code.

Nodes update themselves over the air from this repo's
[Releases](../../releases): each release has one `firmware.bin` that every
node runs. A node accepts updates only from
`https://github.com/tgossland/wellwater-firmware/releases/download/` and checks
the download's TLS certificate.
