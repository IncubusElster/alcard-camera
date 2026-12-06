# Alcard Camera

Camera and gallery for Cardputer Zero. The Rust application talks to Wayland directly and uses GStreamer and libcamera for the ISP. The capture timestamp plugin, desktop entry and device access rule are in `data/`.

## Build

During the repository split, use the shared libraries from Alcard commit `3c135422baec4222b1d6ca809c5691046944eb9e`. Place this checkout at `rust/apps/alcard-camera` alongside the Alcard `rust/crates` sources, `rust/Cargo.toml`, and the corresponding font and status artwork. The graphical Shell sources are optional. The integration checkout supplies the APKBUILD and signed-package builder.

In a prepared Alpine aarch64 environment with Rust, a C compiler, pkg-config, xkbcommon, GStreamer and the gst-plugins-base development files, run the following commands.

```sh
cargo test --locked
cargo build --release --locked
```

The hardware-only ISP measurement requires exclusive access to a Cardputer camera. See the Alcard testing guide for its command and prerequisites.

## License

Copyright (C) 2026 Alcard contributors. Original application code is licensed under GPL-3.0-or-later. See LICENSE.
