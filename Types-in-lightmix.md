`lightmix` have two types to control multiple waves, `lightmix.Wave` and `lightmix.Composer`.

For instance, I wrote the following contents in Japanese. I'm sorry for English speakers...

# `lightmix.Wave`

## フィールド

この型はPCM音源の波形を `[]const f32` として保存しています。 `Wave`型は、五つのフィールドを持っています。

- data
- allocator
- sample<sub>rate</sub>
- channels
- bits

### `data`

PCM音源の波形を保存しているフィールド。型は `[]const f32` 。直接読み出すことも可能です（ `const first_sample: f32 = wave.data[0];` のように）。

後述の `Wave.allocator` によってメモリが割り当てられていることに注意。スコープを抜ける時には `Wave.deinit()` 関数を実行しないと、メモリリークになります。

### `allocator`

`Wave.data` にメモリを割り当てている、そのアロケータ。 `Wave.filter()` 用の関数内でも使用可能のため、私はフィルター関数内でよく使っています。

```zig
    const std = @import("std");
    const lightmix = @import("lightmix");

    const Wave = lightmix.Wave;

    pub fn main() !void {
        const allocator = std.testing.allocator;
        const data: []const f32 = &[_]f32{};
        const wave: Wave = Wave.init(data, allocator, .{
            .sample_rate = 44100,
            .channels = 1,
            .bits = 16,
        }).filter(filter_fn);
        defer wave.deinit();
    }

    fn filter_fn(original_wave: Self) !Wave {
        var result = std.ArrayList(f32).init(original_wave.allocator);

        for (0..original_wave.sample_rate) |_|
            try result.append(0.0);

        return Self{
            .data = try result.toOwnedSlice(),
            .allocator = original_wave.allocator,

            .sample_rate = original_wave.sample_rate,
            .channels = original_wave.channels,
            .bits = original_wave.bits,
        };
    }
```

### `sample_rate`

このPCM音源のサンプルレート。

### `channels`

このPCM音源のチャンネル数。

### `bits`

このPCM音源のビット数。

## メソッド

`lightmix.Wave` は、いくつかのメソッドを持っています。

- `Wave.init()`
- `Wave.deinit()`
- `Wave.mix()`
- `Wave.fill_zero_to_end()`
- `Wave.from_file_content()`
- `Wave.write()`
- `Wave.filter_with()`
- `Wave.filter()`
- `Wave.debug_play()`

### `Wave.init()`

initメソッドは、オブジェクト指向プログラミングでの `コンストラクタ` に似た動作をします。initメソッドは以下のリストを引数として受け取ります。

1. `[]const f32`
1. `std.mem.Allocator`
1. `Wave.initOptions`

`Wave.initOptions` は、三つのフィールドを持っています。これらのフィールドは、いずれも `usize` 型です。

- sample<sub>rate</sub>
- channels
- bits

このメソッドは、 `Wave.data` 用に、引数に渡されているアロケータでメモリ確保を行います。そのため、この関数を使って `Wave` を作成した方が、スムーズに処理を行うことが出来ます。

### `Wave.deinit()`

このメソッドは、 `Wave.data` 用に確保されているメモリを解放します。 `defer` 文と使用するのが好ましいでしょう。

```zig
    const wave: Wave = generate_wave();
    defer wave.deinit();
```

### `Wave.filter()`

このメソッドは、引数に `Wave` と一つの関数を受け取ります。この関数を使用すると、引数に与えられた関数に、受け取った `Wave` を渡し、それの結果を受け取ります。シンセサイザーでよく見かける `フィルター機能` を搭載したくて、私はこれを作りました。

以下は引数のリストです。

1. `self: Wave`
1. `filter_fn: fn (self: Self) anyerror!Self`

あなたのZig関数を、lightmixでのフィルターとして使うには、型情報を合わせないといけません。

```zig
    /// This filter function is valid.
    fn valid_filter(original_wave: Wave) !Wave {
        // ~~~ ANY PROCESS IN FILTER
    }

    /// This filter function is invalid because this function receives two values.
    fn invalid_argument(original_wave: Wave, samples: usize) !Wave {
        // ~~~ ANY PROCESS IN FILTER
    }

    /// This filter function is also invalid because this function returns other type.
    fn invalid_return_type(original_wave: Wave) !?Wave {
        // ~~~ ANY PROCESS IN FILTER
    }
```

### `Wave.filter_with()`

このメソッドは `Wave.filter()` の拡張版です。この関数は、フィルターとして使用される関数に引数を与えるために使われます。

以下は、この関数の引数のリストです。

1. `self: Wave`
1. `comptime args_type: type`
1. `filter_fn: fn (self: Self, args: args_type) anyerror!Self`
1. `args: args_type`

```zig
    //! This method allows you to let filter function receives another arguments.

    const wave: Wave = Wave.init(your_data, allocator, .{
        .sample_rate = 44100,
        .channels = 1,
        .bits = 16,
    }).filter_with(Args, filter_with_args, .{ .samples = 100 });

    fn filter_with_args(
        original_wave: Self,
        args: Args,
    ) !Self {
        // ~~~ ANY PROCESS IN FILTER ~~~
    }

    /// You can use only one argument, then this filter function cannot be used.
    fn invalid_filter(
        original_wave: Self,
        args: Args,
        second_args: usize,
    ) !Self {
    }
```

### `Wave.debug_play()`

このメソッドは、 `with_debug_features` というビルドオプションを有効化する、且つ `portaudio-2.0` と `sndfile` Cライブラリをインストールしていることで、使用出来るようになります。

ビルドオプションを有効化するには、 `build.zig` 内で以下のようにします。

```diff
-const lightmix = b.dependency("lightmix", .{});
+const lightmix = b.dependency("lightmix", .{ .with_debug_features = true });
```

ビルドオプションを有効化したら、 `portaudio-2.0` と `sndfile` をインストールし、あなたの `std.Build.Step.Compile` にリンクしてください。

```zig
//! In build.zig...

const lib = b.addLibrary(.{
    .linkage = .static,
    .name = "your-library",
    .root_module = lib_mod,
});
lib.linkLibC();
lib.linkSystemLibrary("portaudio-2.0");
lib.linkSystemLibrary("sndfile");
b.installArtifact(lib);
```

# `lightmix.Composer`

TODO: Write down how to use \`lightmix.Composer\`…
