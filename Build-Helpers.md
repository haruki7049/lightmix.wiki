# Build Helpers

lightmix exposes several build-time helper functions in its `build.zig`. These functions allow you to generate WAV files and play audio as part of the `zig build` workflow, without writing any runtime code.

To use them, import lightmix's `build.zig` in your own `build.zig`:

```zig
const std = @import("std");
const l = @import("lightmix");

pub fn build(b: *std.Build) !void {
    // ...
}
```

______________________________________________________________________

## `addWave`

```zig
pub fn addWave(
    b: *std.Build,
    mod: *std.Build.Module,
    options: CreateWaveOptions,
) anyerror!*CompileWave
```

Creates a build step that calls a user-defined function in `mod` to generate a `Wave`, then writes the result to a WAV file during `zig build`.

Returns a `*CompileWave` whose `.step` field you can wire into the build graph with `installWave` or directly with `b.getInstallStep().dependOn(wave.step)`.

### User function requirements

The module passed as `mod` must export a function with the following signature:

```zig
pub fn gen(init: std.process.Init) !lightmix.Wave(T)
```

- The function name defaults to `"gen"` and can be changed via `CreateWaveOptions.func_name`.
- `T` can be `f32`, `f64`, `f80`, or `f128`.
- The `init` argument (`std.process.Init`) is provided automatically by the generated build runner—use `init.arena.allocator()` to obtain an arena allocator.

### `CreateWaveOptions`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `func_name` | `[]const u8` | `"gen"` | Name of the wave-generation function in the module |
| `path` | `std.Build.InstallDir` | `.{ .custom = "share" }` | Install directory relative to the install prefix |
| `optimize` | `std.lang.Optimize` | `.fast` | Optimization mode for the wave generator executable |
| `format` | `FormatOptions` | *(required)* | Output format (currently only `.wav`) |

> **Note**: `addWave` automatically handles cross-compilation target resolution to ensure the generator executable runs on the host build machine. Generator executables are cached per build instance when the module, function name, and optimization mode match across multiple calls.

### `FormatOptions` / `WavOptions`

```zig
pub const FormatOptions = union(enum) {
    wav: WavOptions,
};

pub const WavOptions = struct {
    name: []const u8 = "result.wav", // Output filename
    bits: u16,                        // Bit depth (e.g. 16, 24, 32)
    format_code: z_wav.FormatCode,    // .pcm or .ieee_float
    use_fact: bool = false,           // Include fact chunk in WAV header
    use_peak: bool = false,           // Include PEAK chunk in WAV header
    peak_timestamp: u32 = 0,          // Timestamp (Unix epoch seconds) for PEAK chunk
};
```

**`WavOptions` Fields**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `[]const u8` | `"result.wav"` | Output WAV filename |
| `bits` | `u16` | *(required)* | Bit depth (e.g., `16`, `24`, `32`) |
| `format_code` | `z_wav.FormatCode` | *(required)* | Audio format code (`.pcm` or `.ieee_float`) |
| `use_fact` | `bool` | `false` | Include a `fact` chunk in the WAV header |
| `use_peak` | `bool` | `false` | Include a `PEAK` chunk in the WAV header |
| `peak_timestamp` | `u32` | `0` | Timestamp written into the `PEAK` chunk when `use_peak` is true |

### `CompileWave`

```zig
pub const CompileWave = struct {
    step: *std.Build.Step,
    root_module: *std.Build.Module,
    name: []const u8,
    create_wave_options: CreateWaveOptions,
    output_file: std.Build.LazyPath, // The generated WAV file
};
```

`output_file` lets other build steps consume the generated WAV file directly (e.g., `b.addInstallFile(wave.output_file, "custom.wav")`).

### Example

**`src/main.zig`** — wave generation function:

```zig
const std = @import("std");
const lightmix = @import("lightmix");
const Wave = lightmix.Wave;

pub fn gen(init: std.process.Init) !Wave(f64) {
    const allocator = init.arena.allocator();
    var samples: [44100]f64 = undefined;
    for (0..samples.len) |i| {
        const t = @as(f64, @floatFromInt(i)) / 44100.0;
        samples[i] = 0.5 * @sin(440.0 * 2.0 * std.math.pi * t);
    }
    return Wave(f64).init(samples[0..], allocator, .{
        .sample_rate = 44100,
        .channels = 1,
    });
}
```

**`build.zig`**:

```zig
const std = @import("std");
const l = @import("lightmix");

pub fn build(b: *std.Build) !void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const lightmix = b.dependency("lightmix", .{});

    const mod = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "lightmix", .module = lightmix.module("lightmix") },
        },
    });

    // Generate result.wav in zig-out/share/ during `zig build`
    const wave = try l.addWave(b, mod, .{
        .func_name = "gen", // optional, "gen" is the default
        .format = .{ .wav = .{
            .name = "result.wav",   // optional, "result.wav" is the default
            .bits = 16,
            .format_code = .pcm,
        } },
    });
    l.installWave(b, wave);
}
```

Running `zig build` produces `zig-out/share/result.wav`.

______________________________________________________________________

## `installWave`

```zig
pub fn installWave(b: *std.Build, wave: *CompileWave) void
```

Registers the `CompileWave` step with the default install step so that `zig build` automatically generates the WAV file.

Equivalent to:

```zig
b.getInstallStep().dependOn(wave.step);
```

______________________________________________________________________

## `currentTimestamp`

```zig
pub fn currentTimestamp(b: *std.Build) u32
```

Returns a timestamp in seconds since the Unix epoch, suitable for `WavOptions.peak_timestamp`.

- If the `SOURCE_DATE_EPOCH` environment variable holds a valid unsigned integer, that value is returned so builds stay reproducible. Otherwise the current wall-clock time is used.
- Values outside the `u32` range are saturated instead of trapping.

> **Note**: a wall-clock value changes on every `zig build`, so the generated wave is not cached across invocations. Leave `peak_timestamp` at its default (`0`) for a reproducible output.

```zig
const wave = try l.addWave(b, mod, .{
    .format = .{ .wav = .{
        .bits = 16,
        .format_code = .pcm,
        .use_peak = true,
        .peak_timestamp = l.currentTimestamp(b),
    } },
});
```

______________________________________________________________________

## `addPlay`

```zig
pub fn addPlay(
    b: *std.Build,
    wave: *CompileWave,
    options: PlayOptions,
) anyerror!*std.Build.Step.Run
```

Creates a build step that calls the wave-generation function and then plays the result through the system audio output with `Wave(T).play()` (see \[[Wave-API]\] for the playback backends). Returns a `*std.Build.Step.Run` that can be registered with `installPlay` or wired manually.

> **Migration note (0.27.0)**: the `optimize` option is now `std.lang.Optimize`, and its tags were renamed: `.Debug` → `.debug`, `.ReleaseSafe` → `.safe`, `.ReleaseFast` → `.fast`, `.ReleaseSmall` → `.small`. The defaults are unchanged in meaning. Passing the result of `b.standardOptimizeOption(.{})` needs no change; only literal tags in your `build.zig` must be renamed.

### `PlayOptions`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `exe_name` | `[]const u8` | `"play_wave"` | Name of the generated play executable |
| `optimize` | `std.lang.Optimize` | `.debug` | Optimization mode for the play executable |

### Example

```zig
const wave = try l.addWave(b, mod, .{
    .format = .{ .wav = .{ .bits = 16, .format_code = .pcm } },
});
const play = try l.addPlay(b, wave, .{});
l.installPlay(b, play);
```

Running `zig build` will generate the wave **and** play it through the speakers.

______________________________________________________________________

## `installPlay`

```zig
pub fn installPlay(b: *std.Build, play: *std.Build.Step.Run) void
```

Registers the play step with the default install step so that `zig build` automatically plays the audio.

Equivalent to:

```zig
b.getInstallStep().dependOn(&play.step);
```

______________________________________________________________________

## Combining `addWave` and `addPlay`

You can use both together to generate a file **and** play it in the same build:

```zig
const wave = try l.addWave(b, mod, .{
    .format = .{ .wav = .{ .bits = 16, .format_code = .pcm } },
});
l.installWave(b, wave); // writes zig-out/share/result.wav

const play = try l.addPlay(b, wave, .{});
l.installPlay(b, play); // also plays through speakers
```

______________________________________________________________________

## See also

- \[[Wave-API]\] — Runtime wave creation and manipulation
- [build-time-generation example](https://github.com/haruki7049/lightmix/tree/main/examples/05-advanced/build-time-generation)
- [build-time-play example](https://github.com/haruki7049/lightmix/tree/main/examples/05-advanced/build-time-play)
