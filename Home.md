# lightmix

`lightmix` is an audio processing library written in Zig. It enables developers to generate, mix, and process audio waveforms programmatically as part of the standard build workflow.

## Why lightmix?

- **Build-time audio generation**: Audio files (WAV) are treated as build artifacts. Running `zig build` produces WAV files just as it would a binary executable.
- **Standard toolchain integration**: No specialized IDEs or runtimes—just the Zig build system and your preferred editor.
- **Type-safe, generic API**: `Wave(T)` uses Zig's type system for compile-time sample-type checking.
- **Advanced mixing & channel routing**: Auto-upmix/downmix between mono and stereo, custom channel routing with gain matrices, and optional saturating mixing.

## Pages

| Page | Description |
|------|-------------|
| \[[Installation]\] | How to add lightmix to your Zig project |
| \[[Wave-API]\] | `Wave(T)` type — creating, mixing, channel conversion, reading, writing, and playing audio |
| \[[Build-Helpers]\] | Build-time helpers: `addWave`, `installWave`, `addPlay`, `installPlay`, `currentTimestamp` |

## Quick Start

```zig
const std = @import("std");
const lightmix = @import("lightmix");
const Wave = lightmix.Wave;

pub fn main() !void {
    const allocator = std.heap.page_allocator;

    // Generate a 440 Hz sine wave (A4 note), 1 second at 44100 Hz
    var samples: [44100]f64 = undefined;
    for (0..samples.len) |i| {
        const t = @as(f64, @floatFromInt(i)) / 44100.0;
        samples[i] = 0.5 * @sin(440.0 * 2.0 * std.math.pi * t);
    }

    const wave = try Wave(f64).init(samples[0..], allocator, .{
        .sample_rate = 44100,
        .channels = 1,
    });
    defer wave.deinit();

    const file = try std.fs.cwd().createFile("result.wav", .{});
    defer file.close();
    const buf = try allocator.alloc(u8, 10 * 1024 * 1024);
    defer allocator.free(buf);
    var writer = file.writer(buf);

    try wave.write(.wav, &writer.interface, .{
        .format_code = .pcm,
        .bits = 16,
    });
    try writer.interface.flush();
}
```

See \[[Installation]\] to add lightmix as a dependency, then browse the [examples directory](https://github.com/haruki7049/lightmix/tree/main/examples) for more.

## Version

**lightmix 0.27.0** — requires Zig **0.17.1** or later.

This project follows Ziglang's minor version.

> **Migration note (0.27.0)**: lightmix now requires Zig 0.17.1 and depends on zigggwavvv 3.0.0. `Composer(T)` was removed without a deprecation period; arrange waves yourself with the public `Wave(T)` API (see the [0.27.0 release notes](https://github.com/haruki7049/lightmix/releases/tag/0.27.0)) or stay on 0.26.0.

## Resources

- [Source code](https://github.com/haruki7049/lightmix)
- [API Documentation](https://haruki7049.github.io/lightmix)
- [Examples](https://github.com/haruki7049/lightmix/tree/main/examples)
