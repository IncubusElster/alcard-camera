# Alcard Camera

Camera and gallery for Cardputer Zero. The Rust application talks to Wayland directly and uses GStreamer and libcamera for the ISP. The capture timestamp plugin, desktop entry and device access rule are in `data/`.

## Build

Clone Camera with `git clone --recurse-submodules`. For an existing clone, run `git submodule update --init` from the repository root. The commit recorded at `vendor/alcairn-libs` supplies the input, localization, shared Settings and UI code, including the font and icons. Camera builds directly from this checkout. The Alcard integration project supplies the APKBUILD and signing tools.

In a prepared Alpine aarch64 environment with Rust, a C compiler, pkg-config, xkbcommon, GStreamer and the gst-plugins-base development files, run the following commands.

```sh
cargo test --locked
cargo build --release --locked
```

The hardware-only ISP measurement requires exclusive access to a Cardputer camera. See the Alcard testing guide for its command and prerequisites.

## License

Copyright (C) 2026 Alcard contributors. Original application code is licensed under GPL-3.0-or-later. See LICENSE.
