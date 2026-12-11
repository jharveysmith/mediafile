mediafile
=========

A Ruby gem for reading music file tags, plus `music_cp`, a command-line tool
that copies or transcodes a music collection into a clean, tag-based folder
layout.

Supported formats: **flac**, **mp3**, **m4a**, **wav**.

## Installation

```sh
gem install mediafile
```

Requires Ruby 3.1 or newer and the [TagLib](https://taglib.org/) C++ library
(used through `taglib-ruby`). On most systems install the TagLib development
package first, e.g. `taglib` / `libtag1-dev` / `taglib-devel`.

Transcoding shells out to external programs, which must be on your `$PATH`:

| Program  | Used for                          |
|----------|-----------------------------------|
| `flac`   | decoding and encoding FLAC        |
| `lame`   | encoding MP3                      |
| `sox`    | decoding MP3                      |
| `ffmpeg` | decoding M4A                      |

A warning is printed at startup if any of them are missing. Plain copying
(`--copy`) needs none of them.

## music_cp

```sh
music_cp -r ~/Music/flac -d /media/player/Music
```

`music_cp` lists the files it found and the transcode table it will use, asks
for confirmation, then copies each file to:

```
<destination>/<Album_Artist>/<Album>/<NN>-<Title>.<ext>
```

Multi-disc albums are named `<disc>_<NN>-<Title>.<ext>`. Names are built from
the file's tags and cleaned up for portability (spaces become `_`,
punctuation is stripped, `&` becomes `and`, words are capitalized). When a tag
is missing, the original file name is used.

By default **FLAC and WAV files are transcoded to MP3** (`lame --preset
extreme`); everything else is copied as-is.

### Options

| Option | Description |
|---|---|
| `-f`, `--file FILE\|DIR` | File or directory to copy. Directories are scanned non-recursively. Comma-separated, may be repeated. |
| `-r`, `--recursive DIR` | Directory to scan recursively. Comma-separated, may be repeated. |
| `-d`, `--destination PATH` | Where to copy to (default `.`). Created if it doesn't exist. |
| `--transcode FROM=TO[,...]` | Transcode table, e.g. `flac=mp3,wav=flac`. Default `flac=mp3,wav=mp3`. |
| `-c`, `--copy` | Turn off transcoding; copy every file as-is. Can't be combined with `--transcode`. |
| `-x`, `--exclude PATTERN` | Skip files whose path matches the regex. Accepts `pattern` or `/pattern/flags`. Comma-separated, may be repeated. |
| `-t`, `--threads NUM` | Number of worker threads. Defaults to about half your CPU cores. |
| `--set-aa ALBUM_ARTIST` | Force the album artist on every copied track (and use it for the folder name). |
| `--[no-]progress` | Show per-file progress (default on). |
| `-y`, `--yes` | Don't ask for confirmation. |
| `-v`, `--[no-]verbose` | Verbose output. |
| `--debug` | Debug output (implies `--verbose`). |
| `-V`, `--version` | Print the version and exit. |
| `-h`, `--help` | Show help. |

### Examples

Copy a whole library to a player, transcoding lossless files to MP3:

```sh
music_cp -r ~/Music -d /media/player/Music
```

Copy without transcoding, skipping anything with "live" in the path
(case-insensitive):

```sh
music_cp -c -r ~/Music -d /backup/Music -x '/live/i'
```

Convert WAV rips to FLAC and leave everything else alone, unattended:

```sh
music_cp --transcode wav=flac -r ~/Rips -d ~/Music -y
```

Gather a compilation under one album artist:

```sh
music_cp -f ~/Downloads/soundtrack --set-aa "Various Artists" -d ~/Music
```

### Behaviour notes

- **Existing files are skipped.** If the destination file already exists it is
  left untouched, so re-running against the same destination only copies new
  files.
- **Safe writes.** Each file is written to a hidden `.<name>.<ext>` temp file
  and renamed into place when finished, so an interrupted run never leaves a
  half-written track.
- **Duplicate detection.** Source files are compared by MD5; identical files
  under different names are copied once and listed in a report at the end.
- **Tags and cover art.** Tags are carried over when transcoding. A comment
  noting the source path (and transcode time) is added. Cover art is embedded
  from a `cover.jpg` next to the source file, or from the source file's own
  embedded front cover, unless the destination already has one.
- Files that fail to copy or transcode are listed at the end of the run, with
  the decoder/encoder error output.

## Library usage

```ruby
require 'mediafile'

# Copy a set of files with the same engine music_cp uses
copier = MediaFile::BulkMediaCopy.new(
  Dir.glob('/music/**/*.flac'),
  destination_root: '/media/player/Music',
  transcode: { flac: :mp3 },
  progress: true
)
copier.run 4 # number of threads

# Work with a single file
file = MediaFile::MediaFile.new('/music/song.flac', base_dir: '/out')
file.out_path(transcode_table: { flac: :mp3 }) # => "/out/Artist/Album/01-Title.mp3"
file.copy(transcode_table: { flac: :mp3 })
```

## Development

```sh
bundle install
bundle exec ruby -Ilib bin/music_cp --help
rake            # runs rubocop (Lint, Bundler, Performance, Security)
rake build_gem  # builds mediafile-<version>.gem
```

## License

MIT. See [LICENSE](LICENSE).
