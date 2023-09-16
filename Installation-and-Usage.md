## Installation

### System Requirements

#### Operating System

**sf6vid** was tested on and works on Windows, macOS and Ubuntu, with some quality and user experience issues experienced on Ubuntu running in Windows Subsystem for Linux (WSL). 


##### Issues in Ubuntu running in Windows Subsystem for Linux (WSL)

Installing ffmpeg 6+ on Ubuntu running in Windows Subsystem for Linux (WSL) can be tedious. Users may need to download the binaries manually and install them since (currently), the latest version available through `apt-get` is 4, not 6. The default filter `pixelize` is supported only in 6+ so an extra flag will need to be provided when using an ffmpeg version before 6.

You can read more about the quality issues and how to configure the blur on the [Blur Settings](https://github.com/techygrrrl/sf6vid/wiki/Blur-settings) page.


#### ffmpeg

**[ffmpeg](https://ffmpeg.org/)** and `ffprobe` commands must be available. Version 6 is required to use the `pixelize` filter (default). Works with version 4+ when providing the `--box-blur` filter.

The easiest ways to get `ffmpeg`:

- **macOS**: install with [homebrew](https://brew.sh/): `brew install ffmpeg`
- **Windows**: install with [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget): `winget install ffmpeg`
- **Ubuntu**: install with the OS package manager or [download a binary](https://github.com/BtbN/FFmpeg-Builds/releases) and install it manually


### Install manually

Download the release for your operating system from the [releases page](https://github.com/techygrrrl/sf6vid/releases). You can put this somewhere on your path, e.g. in macOS and Linux, you can put it in `/usr/local/bin` or `/usr/bin`.


### Install using `go install`

If you use Go and would like to install it with `go install` you can do the following:

    go install github.com/techygrrrl/sf6vid@latest



## Updating

### Manual installs

If you installed manually, see the uninstallation directions below to uninstall first before re-installing.


### Installs using `go install`

If you installed with `go install`, you can run a similar command with the specific version number to bypass the cache:

    go install github.com/techygrrrl/sf6vid@0.2.0

Or learn about how to use the cache with the command `go help cache`.


### Uninstalling

Just remove the binary from wherever you installed it.

If you installed it with `go install`, you can find the binary by opening your Go path and deleting the binary.

    open $GOPATH

You can also delete the binary directly from the Go path:

    rm $GOPATH/bin/sf6vid


## Usage

```text
Usage:
  sf6vid [command]

Available Commands:
  censor      Censor the player information in a video
  help        Help about any command

Flags:
  -h, --help   help for sf6vid

Use "sf6vid [command] --help" for more information about a command.
```

### censor

```text
Censor either the player 1 or player 2 identifying information in the video.
If the output path already exists, it will be replaced.

Usage:
  sf6vid censor [flags]

Flags:
      --blur int        Custom blur value for when the box blur is used (requires --box-blur flag otherwise this value will be ignored) (default 6)
      --box-blur        Use the box blur filter instead of the new pixelize filter (pixelize requires ffmpeg 6+)
  -h, --help            help for censor
  -i, --input string    Path to input file
      --open            Open the file after running this command
  -o, --output string   Path to output file
      --p1              Censor player 1 side
      --p2              Censor player 2 side
```