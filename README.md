# VASFILE

**VASFILE** means both **Video as File** and **(V)ideo (AS)CII (FILE)**.

VASFILE converts a video into a sequence of ASCII text frames. The generator also writes a standalone `playback.py` into the output directory, so the generated frames can be played without downloading another script.

## Requirements

- Python 3.10+
- OpenCV
- NumPy

Install the required dependencies:

```bash
python -m pip install opencv-python numpy
```

For a more informative progress display during generation, you can optionally install `tqdm`:

```bash
python -m pip install tqdm
```

VASFILE works normally without it; the generated `playback.py` uses only the Python standard library.

## Generate frames

```bash
python vasfile.py input.mp4 --output ./output
```

Example with a custom palette:

```bash
python vasfile.py input.mp4 -o ./output --width 120 --fps 24 --charset " .1@" --sharpness 1.2 --motionblur 0.5

Convert only a section of the source video (from 12.5 seconds up to, but not including, 45 seconds):

```bash
python vasfile.py input.mp4 -o ./output --start 12.5 --end 45
```
```

The custom charset is interpreted from darkest to brightest. VASFILE maps grayscale pixel values to the supplied characters in their given order; it does not attempt to calculate the visual brightness of the characters themselves. Spaces are valid palette characters.

Built-in palettes:

| Name | Palette |
|---|---|
| `standard` | ` .:-=+*#%@` |
| `blocks` | ` ░▒▓█` |
| `binary` | ` █` |

### Generator options

| Option | Default | Description |
|---|---:|---|
| `input` | Required | Input video |
| `-o, --output` | Required | Output directory |
| `--fps` | Source FPS | Output frame rate; cannot exceed source FPS |
| `--start` | `0` | Start time in source video, in seconds (inclusive) |
| `--end` | End of video | End time in source video, in seconds (exclusive) |
| `--width` | `80` | ASCII frame width |
| `--height` | Automatic | ASCII frame height; preserves aspect ratio with character-cell correction |
| `--sharpness` | `1.0` | Unsharp-mask strength (`0` disables sharpening; range `0`–`5`) |
| `--motionblur` | `0.0` | DIS dense-optical-flow temporal blur (`0` disables it; range `0`–`1`) |
| `--charset` | `standard` | Built-in preset or custom dark-to-light character palette |
| `--overwrite` | Off | Replace existing VASFILE output files |
| `--playback-help` | Off | Print the standalone player's help |
| `--version` | — | Print VASFILE version |

Run `python vasfile.py --help` to see the generator options and the playback options together.

## Output

A successful conversion creates:

```text
output/
├── frame0001.txt
├── frame0002.txt
├── frame0003.txt
├── ...
├── frameinfo.json
└── playback.py
```

`frameinfo.json` stores the frame rate, frame count, dimensions, charset, sharpness and motion-blur settings, source video information, and VASFILE version. It also records the selected source clip boundaries and the number of source frames processed.

VASFILE applies moderate unsharp masking by default after resizing each frame to its ASCII dimensions. This emphasizes local contrast and small edges before grayscale values are mapped to characters. Set `--sharpness 0` to disable it; the supported range is `0`–`5`.

Temporal motion blur is optional. `--motionblur` uses OpenCV's DIS Dense Optical Flow to estimate pixel-level movement between consecutive resized grayscale frames. VASFILE reprojects the accumulated temporal image into the current frame with `cv2.remap()` before blending, helping motion trails follow moving objects instead of remaining at their previous screen positions. Its `0`–`1` strength controls temporal persistence, with a maximum time constant of 250 ms. Flow and trail state are updated for every decoded source frame, even when the requested output FPS is lower. The effect is computed at the ASCII output dimensions to keep processing practical; fast motion, occlusion, and abrupt scene changes can still produce artifacts.

## Play the frames

From the output directory:

```bash
python playback.py
```

The player writes the current frame to `cframe.txt` by default. This is useful with editors or other tools that reload a file when it changes.

Examples:

```bash
python playback.py --speed 1.5
python playback.py --loop
python playback.py --reverse
python playback.py --start 100 --end 500
python playback.py -o /tmp/current-frame.txt --no-terminal
```

### Playback options

| Option | Default | Description |
|---|---:|---|
| `-i, --input` | `.` | Directory containing frames and `frameinfo.json` |
| `-o, --output` | `cframe.txt` | File overwritten with the current frame |
| `--speed` | `1.0` | Playback speed multiplier |
| `--loop` | Off | Repeat playback |
| `--start` | `1` | First frame number (1-based, inclusive) |
| `--end` | Last frame | Last frame number (1-based, inclusive) |
| `--reverse` | Off | Play the selected range backwards |
| `--no-terminal` | Off | Suppress per-frame diagnostics |

Press `Ctrl+C` to stop playback cleanly; the player exits with status code `130` without printing a traceback.

The default diagnostic line is intentionally compact:

```text
frame=125/300 index=124 time=00:00:04.133/00:00:10.000 write=2.41ms elapsed=4.167 output=cframe.txt
```

- `frame` is the 1-based frame number and total frame count.
- `index` is the 0-based frame index.
- `time` is the frame's timestamp and total video duration.
- `write` measures the time spent in the Python file-write operation; it does not force a physical disk flush.
- `elapsed` is monotonic wall-clock time since playback started.
- `output` is the destination file.

## License

VASFILE is distributed under the WTFPL. See [LICENSE](LICENSE).
