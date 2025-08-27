I will write down my technique on this page.

# Create your `Scale`

If you want to use [12 equal temperament](https://en.wikipedia.org/wiki/12_equal_temperament), you can use the following code:

```zig
//! 12 equal temperament

const std = @import("std");
const testing = std.testing;

const Self = @This();

code: Code,
octave: usize,

pub fn add(self: Self, semitones: isize) Self {
    const self_midi_number: isize = @intCast(12 * (self.octave + 1) + @intFromEnum(self.code));
    const result_midi_number: isize = self_midi_number + semitones;

    const result_code: Code = @enumFromInt(@as(u8, @intCast(@mod(result_midi_number, 12))));
    const result_octave: usize = @intCast(@divTrunc(result_midi_number, 12) - 1);

    return Self{
        .code = result_code,
        .octave = result_octave,
    };
}

pub fn generate_freq(scale: Self) f32 {
    const midi_number: isize = @intCast(12 * (scale.octave + 1) + @intFromEnum(scale.code));
    const exp: f32 = @floatFromInt(midi_number - 69);
    const result: f32 = 440.0 * std.math.pow(f32, 2.0, exp / 12.0);
    return result;
}

/// Codes written by English.
/// The `~s` code means the tone with sharp.
pub const Code = enum(u8) {
    c = 0,
    cs = 1,
    d = 2,
    ds = 3,
    e = 4,
    f = 5,
    fs = 6,
    g = 7,
    gs = 8,
    a = 9,
    as = 10,
    b = 11,
};
```

If you use this code, you can specify a frequency from a code and octave.

```zig
const Scale = @import("./scale.zig");

const frequency: f32 = Scale.generate_freq(.{ .code = .a, .octave = 4 });
try testing.expectApproxEqRel(frequency, 440.0, 0.0001);
```

# Calculate `samples_per_beat` from BPM and Sample rate

```zig
const sample_rate: usize = 44100;
const bpm: usize = 120;

const samples_per_beat: usize = @intFromFloat(@as(f32, @floatFromInt(60)) / @as(f32, @floatFromInt(bpm)) * @as(f32, @floatFromInt(sample_rate)));

try testing.expectEqual(samples_per_beat, 22050);
```