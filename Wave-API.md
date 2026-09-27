# Wave API

`Wave(T)` is a generic type that represents a PCM audio waveform. It holds an owned slice of floating-point audio samples together with metadata (sample rate and channel count).

## Type parameter

`T` is the sample data type. Supported values are `f32`, `f64`, `f80`, and `f128`.

> **Note**: `f32` halves the memory of `f64`, but has only about 7 significant digits. When generating long sine waves, compute the phase in `f64` and cast the samples to `f32`.

```zig
const Wave = lightmix.Wave;

// Wave type for 64-bit floating-point samples
const MyWave = Wave(f64);
```

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `samples` | `[]const T` | Owned slice of audio samples |
| `allocator` | `std.mem.Allocator` | Allocator that owns `samples` |
| `sample_rate` | `u32` | Samples per second (e.g., `44100`) |
| `channels` | `u16` | Number of audio channels (`1` = mono, `2` = stereo) |

______________________________________________________________________

## Creating a Wave

### `init`

```zig
pub fn init(
    samples: []const T,
    allocator: std.mem.Allocator,
    options: InitOptions,
) (MixErrors || std.mem.Allocator.Error)!Self
```

Creates a `Wave` from an existing sample slice. The samples are **deep-copied** into memory owned by `allocator`, so the original slice can be freed or reused after the call.

**Errors**

| Error | Cause |
|-------|-------|
| `InvalidChannelCount` | `options.channels` is zero |
| `InvalidSampleRate` | `options.sample_rate` is zero |
| `UnalignedChannelOffset` | `samples.len` is not a multiple of `options.channels` |
| `OutOfMemory` | Failed to allocate sample buffer |

**`InitOptions`**

| Field | Type | Description |
|-------|------|-------------|
| `sample_rate` | `u32` | Samples per second |
| `channels` | `u16` | Number of audio channels |

**Example**

```zig
const allocator = std.heap.page_allocator;

// Generate a 440 Hz sine wave (A4), 1 second at 44100 Hz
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
```

______________________________________________________________________

## Freeing a Wave

### `deinit`

```zig
pub fn deinit(self: Self) void
```

Frees the memory allocated for `samples`. Call this when the `Wave` is no longer needed to avoid memory leaks.

______________________________________________________________________

## Copying a Wave

### `clone`

```zig
pub fn clone(self: Self, allocator: ?std.mem.Allocator) std.mem.Allocator.Error!Self
```

Returns a deep copy of the wave. If `allocator` is `null`, `self.allocator` is reused. The caller must `deinit` the returned wave.

```zig
const copy = try wave.clone(null);
defer copy.deinit();
```

______________________________________________________________________

## Reading a Wave from a file

### `read`

```zig
pub fn read(
    file_extension: LowLevelInterfaces,
    allocator: std.mem.Allocator,
    reader: *std.Io.Reader,
) anyerror!Self
```

Reads audio data into a new `Wave`. Currently only `.wav` is supported as `file_extension`.

The decoded data is validated with the same rules as `init`:

| Error | Cause |
|-------|-------|
| `InvalidChannelCount` | The decoded channel count is zero |
| `InvalidSampleRate` | The decoded sample rate is zero |
| `UnalignedChannelOffset` | The decoded sample count is not a multiple of the channel count |
| `InvalidFormat` | The WAV data is malformed (e.g., missing `fmt` or `data` chunk) |

**Example — reading from an embedded file**

```zig
var reader = std.Io.Reader.fixed(@embedFile("audio.wav"));
const wave = try Wave(f64).read(.wav, allocator, &reader);
defer wave.deinit();
```

______________________________________________________________________

## Writing a Wave to a file

### `write`

```zig
pub fn write(
    self: Self,
    file_extension: LowLevelInterfaces,
    writer: *std.Io.Writer,
    options: LowLevelInterfaces.writeOptions(file_extension),
) anyerror!void
```

Writes the wave to a `std.Io.Writer`. Currently only `.wav` is supported as `file_extension`.

Because the underlying I/O API requires buffered writes, you must allocate a buffer and use a buffered writer. `write` does not flush: call `writer.interface.flush()` after writing to ensure all bytes are written to disk.

**Out-of-range and non-finite samples**

- Finite samples outside `[-1.0, 1.0]` are not rejected; the codec clamps them when quantizing to PCM.
- `NaN` and infinite samples cannot be quantized, so a PCM write fails with `error.NonFiniteSample`. IEEE float formats store them as they are.
- lightmix itself never sanitizes samples.

**`writeWavOptions`** (used when `file_extension` is `.wav`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `bits` | `u16` | *(required)* | Bits per sample (e.g., `16`, `24`, `32`) |
| `format_code` | `zigggwavvv.FormatCode` | *(required)* | `.pcm` or `.ieee_float` |
| `use_fact` | `bool` | `false` | Include a `fact` chunk in the WAV file |
| `use_peak` | `bool` | `false` | Include a `PEAK` chunk in the WAV file |
| `peak_timestamp` | `u32` | `0` | Timestamp written into the `PEAK` chunk |

**Example**

```zig
const allocator = std.heap.page_allocator;

const file = try std.fs.cwd().createFile("result.wav", .{});
defer file.close();

// Allocate a write buffer (10 MB is enough for most waves)
const buf = try allocator.alloc(u8, 10 * 1024 * 1024);
defer allocator.free(buf);
var writer = file.writer(buf);

try wave.write(.wav, &writer.interface, .{
    .bits = 16,
    .format_code = .pcm,
});
try writer.interface.flush();
```

### `size`

```zig
pub fn size(
    self: Self,
    file_extension: LowLevelInterfaces,
    options: LowLevelInterfaces.sizeOptions(file_extension),
) usize
```

Returns the size in bytes of the file that `write` would produce. For `.wav`, the options are `bits` (required), `use_fact` and `use_peak` (both default `false`). Useful for sizing the write buffer:

```zig
const buf = try allocator.alloc(u8, wave.size(.wav, .{ .bits = 16 }));
```

______________________________________________________________________

## Mixing two Waves

### `mix`

```zig
pub fn mix(
    self: Self,
    other: Self,
    options: mixOptions,
) (MixErrors || std.mem.Allocator.Error)!Self
```

Combines two waves sample-by-sample using a mixer function, returning a **new** `Wave`.

Both waves must have identical `sample_rate`, `channels`, and sample count—otherwise `error.MismatchedWaveProperties` is returned.

**`mixOptions`**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mixer` | `MixerFn` (`*const fn (T, T) T`) | `default_mixing_expression` | Function applied to each sample pair |

`MixerFn` is a function pointer type, so one mixer value can be shared between `Wave(T).mix`, `Composer(T).finalize` and `Composer(T).render_stream`.

Built-in mixers:

| Mixer | Behavior |
|-------|----------|
| `default_mixing_expression` | Plain sum `left + right`; never clamps |
| `saturating_mixing_expression` | Sum clamped to `[-1.0, 1.0]` |

> **Migration note (0.26.0)**: the `normalize` option and the `Wave(T).normalize` method were removed. Scale the samples yourself if you need normalization. `filter` and `filter_with` were also removed: call your filter function directly (e.g., `const out = try decay(f64, wave);`).

**Example — default (additive) mix**

```zig
const mixed = try wave_a.mix(wave_b, .{});
defer mixed.deinit();
```

**Example — custom mixer (average)**

```zig
const mixed = try wave_a.mix(wave_b, .{
    .mixer = struct {
        fn avg(left: f64, right: f64) f64 {
            return (left + right) / 2.0;
        }
    }.avg,
});
defer mixed.deinit();
```

______________________________________________________________________

## Channel Conversion Helpers

### `to_mono`

```zig
pub fn to_mono(self: Self) (ChannelConvertErrors || std.mem.Allocator.Error)!Self
```

Converts the wave to mono (1 channel). Equivalent to `to_channels(1, .{})`: all source channels are averaged.

### `to_stereo`

```zig
pub fn to_stereo(self: Self, pan: f32) (ChannelConvertErrors || std.mem.Allocator.Error)!Self
```

Converts the wave to stereo (2 channels). Equivalent to `to_channels(2, .{ .pan = pan })`. For a mono source, `pan` sets the position (`-1.0` for hard left, `0.0` for center, `1.0` for hard right).

### `to_channels`

```zig
pub fn to_channels(
    self: Self,
    target_channels: u16,
    options: ChannelConvertOptions,
) (ChannelConvertErrors || std.mem.Allocator.Error)!Self
```

Converts wave sample data to a target channel count (upmixing or downmixing), returning a new `Wave`.

Without `options.matrix`:

| Source → Target | Behavior |
|-----------------|----------|
| Mono → Stereo | Applies `options.pan` to the left/right channels |
| Mono → N > 2 | Copies the mono signal to every channel |
| N > 1 → Mono | Averages all source channels |
| N > 1 → M > 1 | Routes channel `i` to channel `i` for every `i < min(N, M)`; extra destination channels are silent, extra source channels are dropped |
| Same channel count | Returns a clone |

**`ChannelConvertOptions`**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `pan` | `f32` | `0.0` | Pan position for mono → stereo, in `[-1.0, 1.0]` |
| `matrix` | `?[]const T` | `null` | Optional gain matrix for custom routing (see below) |

`matrix` is stored row-major with one row per destination channel and one column per source channel, so its length must be `target_channels * self.channels`. Destination channel `j` becomes the sum of `matrix[j * self.channels + i] * source_i`. When set, it takes precedence over `pan` and the default routing, it is applied even when the channel count does not change, and the result is never clamped.

**Errors**

| Error | Cause |
|-------|-------|
| `InvalidChannelCount` | `target_channels` or `self.channels` is zero |
| `InvalidChannelMatrix` | `options.matrix` does not hold `target_channels * self.channels` gains |
| `OutOfMemory` | Failed to allocate the sample buffer |

**Example**

```zig
// Convert to mono
const mono_wave = try wave.to_mono();
defer mono_wave.deinit();

// Convert to stereo with panning (e.g., pan 50% right)
const stereo_wave = try wave.to_stereo(0.5);
defer stereo_wave.deinit();

// Swap the left and right channels of a stereo wave with a gain matrix
const swapped = try stereo_wave.to_channels(2, .{ .matrix = &[_]f64{
    0, 1, // left  <- right
    1, 0, // right <- left
} });
defer swapped.deinit();
```

______________________________________________________________________

## Separating a Wave

### `separate`

```zig
pub fn separate(
    self: Self,
    options: SeparateOptions,
) (SeparateErrors || std.mem.Allocator.Error)!SeparateResult
```

Splits the wave into two new `Wave` instances at a given sample index.

**`SeparateOptions`**

| Field | Type | Description |
|-------|------|-------------|
| `allocator` | `std.mem.Allocator` | Allocator for the two new `Wave` instances |
| `separate_point` | `usize` | Sample index at which to split |

**`SeparateResult`**

| Field | Type | Description |
|-------|------|-------------|
| `initial` | `Wave(T)` | Samples from index `0` to `separate_point` (exclusive) |
| `terminal` | `Wave(T)` | Samples from `separate_point` to the end |

**`SeparateErrors`**

| Error | Cause |
|-------|-------|
| `SeparatingZeroLengthWave` | The wave contains no samples |
| `TooBigSeparatePoint` | `separate_point` is larger than the sample count |
| `UnalignedChannelOffset` | `separate_point` is not a multiple of the channel count |

**Example**

```zig
// Split at 0.5 seconds (22050 samples at 44100 Hz)
const parts = try wave.separate(.{
    .allocator = allocator,
    .separate_point = 22050,
});
defer parts.initial.deinit();
defer parts.terminal.deinit();
```

______________________________________________________________________

## Padding a Wave

### `fill_zero_to_end`

```zig
pub fn fill_zero_to_end(
    self: Self,
    start: usize,
    end: usize,
) (FillZeroErrors || std.mem.Allocator.Error)!Self
```

Returns a new `Wave` of length `end` that contains the original samples up to `start`, with the remaining samples (from `start` to `end`) replaced by zeros (silence).

**`FillZeroErrors`**

| Error | Cause |
|-------|-------|
| `InvalidTruncationRange` | `start` is larger than the sample count or larger than `end` |
| `UnalignedChannelOffset` | `start` or `end` is not a multiple of the channel count |

**Example**

```zig
// Keep the first 0.5 seconds, fill the rest with silence up to 1 second
const padded = try wave.fill_zero_to_end(22050, 44100);
defer padded.deinit();
```

______________________________________________________________________

## Playing a Wave

### `play`

```zig
pub fn play(self: Self) anyerror!void
```

Plays the wave through the system audio output and blocks until playback is complete. This is a developer preview helper: samples are converted to `f32` (a `Wave(f32)` needs no conversion), and the wave is only read, so ownership stays with the caller. If the wave has zero samples, `play` returns immediately.

Playback goes through a Pure Zig backend chosen for the target at compile time. No C library is linked:

| Platform | Backend |
|----------|---------|
| Linux | PulseAudio (also reaches PipeWire), falling back to ALSA |
| macOS | CoreAudio |
| Windows | WinMM |

On other targets, `play` returns `error.UnsupportedPlatform`.

By default the channel count is **adapted to the output device**, so a mono wave is audible on hardware that only accepts stereo. The sample rate is never adapted. `play()` is equivalent to `playWithOptions(.{})`.

**Example**

```zig
try wave.play();
```

### `playWithOptions`

```zig
pub fn playWithOptions(self: Self, options: PlayOptions) anyerror!void
```

Plays the wave like `play`, with options.

**`PlayOptions`**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `channels` | `ChannelPolicy` | `.adapt` | How to treat a channel count the device does not accept |

**`ChannelPolicy`**

| Value | Behavior |
|-------|----------|
| `.adapt` | Convert the wave with `to_channels` to a channel count the device accepts |
| `.strict` | Pass the wave's channel count unchanged; the backend returns an error (e.g., `error.UnsupportedChannels`) if the device rejects it |

### `lightmix.outputChannels`

```zig
pub fn outputChannels(sample_rate: u32) anyerror!?ChannelRange
```

Returns the range of channel counts accepted by the output device that `play` would use for `sample_rate`. Returns `null` when the backend converts channels itself and does not restrict them (a PulseAudio or PipeWire server, CoreAudio, WinMM). `lightmix.ChannelRange` has `min` and `max` fields and a `clamp(channels)` method.

Use it to choose a channel layout yourself before strict playback:

```zig
const range = try lightmix.outputChannels(wave.sample_rate);
const target = if (range) |r| r.clamp(wave.channels) else wave.channels;

const routed = try wave.to_channels(target, .{});
defer routed.deinit();
try routed.playWithOptions(.{ .channels = .strict });
```

> **Note**: For build-time playback, see \[[Build-Helpers]\].

______________________________________________________________________

## See also

- \[[Composer-API]\] — Sequence multiple `Wave` instances in time
- \[[Build-Helpers]\] — Generate WAV files during `zig build`
