# Composer API

`Composer(T)` is a generic type for arranging and overlaying multiple `Wave(T)` instances at specific points in time, then mixing them into a single `Wave(T)`.

## Type parameter

`T` is the sample data type. Must match the `T` used by the `Wave` instances you want to compose. Supported values are `f64`, `f80`, and `f128`.

```zig
const Composer = lightmix.Composer;

// Composer type for 64-bit floating-point samples
const MyComposer = Composer(f64);
```

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `info` | `[]const WaveInfo` | Owned slice of waves and their start times |
| `allocator` | `std.mem.Allocator` | Allocator that owns `info` |
| `sample_rate` | `u32` | Samples per second (e.g., `44100`) |
| `channels` | `u16` | Number of audio channels (`1` = mono, `2` = stereo) |

### `WaveInfo`

```zig
pub const WaveInfo = struct {
    wave: Wave(T),
    start_point: usize, // Sample index where this wave begins
};
```

`start_point` is measured in samples. For example, at 44100 Hz, `start_point = 44100` places the wave at the 1-second mark.

______________________________________________________________________

## Creating a Composer

### `init`

```zig
pub fn init(
    allocator: std.mem.Allocator,
    options: InitOptions,
) InitErrors!Self
```

Creates an empty `Composer` with no waves. Use `append` or `appendSlice` to add waves afterwards.

**`InitErrors`**

| Error | Cause |
|-------|-------|
| `InvalidChannelCount` | `options.channels` is zero |
| `InvalidSampleRate` | `options.sample_rate` is zero |

**`InitOptions`**

| Field | Type | Description |
|-------|------|-------------|
| `sample_rate` | `u32` | Samples per second |
| `channels` | `u16` | Number of audio channels |

**Example**

```zig
const allocator = std.heap.page_allocator;
var composer = try Composer(f64).init(allocator, .{
    .sample_rate = 44100,
    .channels = 1,
});
defer composer.deinit();
```

______________________________________________________________________

### `init_with`

```zig
pub fn init_with(
    info: []const WaveInfo,
    allocator: std.mem.Allocator,
    options: InitOptions,
) std.mem.Allocator.Error!Self
```

Creates a `Composer` pre-populated with the provided `WaveInfo` slice. The slice is copied internally.

**Example**

```zig
const info: []const Composer(f64).WaveInfo = &.{
    .{ .wave = wave_a, .start_point = 0 },
    .{ .wave = wave_b, .start_point = 44100 }, // wave_b starts after 1 second
};

const composer = try Composer(f64).init_with(info, allocator, .{
    .sample_rate = 44100,
    .channels = 1,
});
defer composer.deinit();
```

______________________________________________________________________

## Freeing a Composer

### `deinit`

```zig
pub fn deinit(self: Self) void
```

Frees the memory allocated for the internal `info` slice. This does **not** free the individual `Wave` instances inside each `WaveInfo`—those must be freed separately.

______________________________________________________________________

## Adding waves

### `append`

```zig
pub fn append(
    self: *Self,
    waveinfo: WaveInfo,
) std.mem.Allocator.Error!void
```

Adds a single `WaveInfo` to the composer. Modifies the composer in-place by reallocating the internal slice.

**Example**

```zig
var composer = try Composer(f64).init(allocator, .{ .sample_rate = 44100, .channels = 1 });
defer composer.deinit();

try composer.append(.{ .wave = wave_a, .start_point = 0 });
try composer.append(.{ .wave = wave_b, .start_point = 44100 });
```

______________________________________________________________________

### `appendSlice`

```zig
pub fn appendSlice(
    self: *Self,
    append_list: []const WaveInfo,
) std.mem.Allocator.Error!void
```

Adds multiple `WaveInfo` entries at once. Modifies the composer in-place.

**Example**

```zig
const extra: []const Composer(f64).WaveInfo = &.{
    .{ .wave = wave_c, .start_point = 88200 },
    .{ .wave = wave_d, .start_point = 132300 },
};
try composer.appendSlice(extra);
```

______________________________________________________________________

## Finalizing the composition

### `finalize`

```zig
pub fn finalize(
    self: Self,
    options: Wave(T).mixOptions,
) std.mem.Allocator.Error!Wave(T)
```

Mixes all waves in the composer into a single `Wave(T)` and returns it.

The algorithm:

1. Calculates the total length needed (furthest `start_point + wave.samples.len`).
1. Validates sample index channel alignment for `start_point`.
1. Automatically handles channel conversion (upmixing mono to stereo, or downmixing stereo to mono) when waves with different channel counts are added to the composer.
1. Pads each wave with leading silence to match its `start_point` and trailing silence to reach the total length.
1. Mixes all padded waves sample-by-sample using the provided `mixer` function (supporting optional `normalize` and `saturating_mixing_expression`).

The returned `Wave` must be freed by the caller with `deinit`.

`options` is the same `mixOptions` used by `Wave.mix`. See \[[Wave-API]\] for details.

**Example — basic sequence**

```zig
var composer = try Composer(f64).init(allocator, .{ .sample_rate = 44100, .channels = 1 });
defer composer.deinit();

try composer.append(.{ .wave = note_c, .start_point = 0 });
try composer.append(.{ .wave = note_e, .start_point = 44100 });
try composer.append(.{ .wave = note_g, .start_point = 88200 });

const result = try composer.finalize(.{});
defer result.deinit();
```

**Example — overlapping (chord)**

Waves with the same or overlapping `start_point` are mixed together:

```zig
try composer.append(.{ .wave = note_c, .start_point = 0 });
try composer.append(.{ .wave = note_e, .start_point = 0 }); // same start → chord
try composer.append(.{ .wave = note_g, .start_point = 0 });

const chord = try composer.finalize(.{});
defer chord.deinit();
```

______________________________________________________________________

## Full example

```zig
const std = @import("std");
const lightmix = @import("lightmix");
const Wave = lightmix.Wave;
const Composer = lightmix.Composer;

pub fn main() !void {
    const allocator = std.heap.page_allocator;

    // Helper: generate a sine wave at a given frequency
    const gen = struct {
        fn sineWave(freq: f64, alloc: std.mem.Allocator) !Wave(f64) {
            var samples: [44100]f64 = undefined;
            for (0..samples.len) |i| {
                const t = @as(f64, @floatFromInt(i)) / 44100.0;
                samples[i] = 0.3 * @sin(freq * 2.0 * std.math.pi * t);
            }
            return Wave(f64).init(samples[0..], alloc, .{ .sample_rate = 44100, .channels = 1 });
        }
    };

    const note_c = try gen.sineWave(261.63, allocator); // C4
    defer note_c.deinit();
    const note_e = try gen.sineWave(329.63, allocator); // E4
    defer note_e.deinit();
    const note_g = try gen.sineWave(392.00, allocator); // G4
    defer note_g.deinit();

    var composer = try Composer(f64).init(allocator, .{ .sample_rate = 44100, .channels = 1 });
    defer composer.deinit();

    // Sequence: C → E → G
    try composer.append(.{ .wave = note_c, .start_point = 0 });
    try composer.append(.{ .wave = note_e, .start_point = 44100 });
    try composer.append(.{ .wave = note_g, .start_point = 88200 });

    const result = try composer.finalize(.{});
    defer result.deinit();

    const file = try std.fs.cwd().createFile("sequence.wav", .{});
    defer file.close();
    const buf = try allocator.alloc(u8, 10 * 1024 * 1024);
    defer allocator.free(buf);
    var writer = file.writer(buf);

    try result.write(.wav, &writer.interface, .{ .bits = 16, .format_code = .pcm });
    try writer.interface.flush();
}
```

______________________________________________________________________

## See also

- \[[Wave-API]\] — Creating and manipulating individual waveforms
- \[[Build-Helpers]\] — Generating WAV files at build time
