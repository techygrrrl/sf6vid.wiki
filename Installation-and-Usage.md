## Installation

### System Requirements

- **[ffmpeg](https://ffmpeg.org/)**: this tool uses **ffmpeg** on your system so the `ffmpeg` and `ffprobe` commands must be available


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

    go install github.com/techygrrrl/sf6vid@0.1.2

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
  -b, --blur int        Custom blur value (default 6)
  -h, --help            help for censor
  -i, --input string    Path to input file
      --open            Open the file after running this command
  -o, --output string   Path to output file
      --p1              Censor player 1 side
      --p2              Censor player 2 side
```