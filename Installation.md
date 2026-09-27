# Installation

This page explains how to add lightmix as a dependency to your Zig project.

## Requirements

- Zig **0.16.0** or later

## 1. Fetch the dependency

Run `zig fetch` to download lightmix and record its hash automatically:

```sh
zig fetch --save https://github.com/haruki7049/lightmix/archive/refs/tags/0.26.0.tar.gz
```

This updates your `build.zig.zon` with a `.lightmix` entry similar to:

```zig
.{
    .name = .my_project,
    .version = "0.1.0",
    .dependencies = .{
        .lightmix = .{
            .url = "https://github.com/haruki7049/lightmix/archive/refs/tags/0.26.0.tar.gz",
            .hash = "<hash recorded by zig fetch>",
        },
    },
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
    },
}
```

> **Tip**: For local development you can also use `.lightmix = .{ .path = "../lightmix" }`.

## 2. Import the module in `build.zig`

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const lightmix = b.dependency("lightmix", .{});

    const exe_mod = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "lightmix", .module = lightmix.module("lightmix") },
        },
    });

    const exe = b.addExecutable(.{
        .name = "my_project",
        .root_module = exe_mod,
    });
    b.installArtifact(exe);
}
```

## 3. Import lightmix in your source code

```zig
const lightmix = @import("lightmix");
const Wave = lightmix.Wave;
const Composer = lightmix.Composer;
```

## Playback backends

`Wave(T).play()` uses a Pure Zig backend selected for the target at compile time. No C library is linked and no platform SDK is required:

| Platform | Backend |
|----------|---------|
| Linux | PulseAudio (also reaches PipeWire), falling back to ALSA |
| macOS | CoreAudio (AudioToolbox is loaded at runtime with `dlopen`, so no macOS SDK is needed) |
| Windows | WinMM |

On other targets, `play()` returns `error.UnsupportedPlatform`.

## Next steps

- \[[Wave-API]\] — Create and manipulate waveforms
- \[[Composer-API]\] — Sequence multiple waveforms in time
- \[[Build-Helpers]\] — Generate WAV files at build time
