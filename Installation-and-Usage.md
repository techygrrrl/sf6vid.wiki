## Installation

### System Requirements

#### Operating System

**sf6vid** was tested on and works on Windows, macOS and Ubuntu. 


#### ffmpeg

**[ffmpeg](https://ffmpeg.org/)** and `ffprobe` commands must be available. Version 6 is required to use the `pixelize` filter (default). Works with version 4+ when providing the `--box-blur` filter.

The easiest ways to get `ffmpeg`:

- **macOS**: install ffmpeg with [homebrew](https://brew.sh/): `brew install ffmpeg`
- **Windows**: install ffmpeg with [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget): `winget install ffmpeg`
- **Ubuntu**: install ffmpeg with the OS package manager or [download a binary](https://johnvansickle.com/ffmpeg/) and install it manually. Note, currently only version 4 is available via `apt-get` but version 6 is required to use the new `pixelize` filter so you may want to download and install a binary to get all of the features.


### Install sf6vid manually (more complicated)

Download the release for your operating system from the [releases page](https://github.com/techygrrrl/sf6vid/releases). You can put this somewhere on your path, e.g. in macOS and Linux, you can put it in `/usr/local/bin` or `/usr/bin`, or in `C:\Windows\System32` Windows.  You can also create a directory specific for local user installs, e.g. `~/.local/bin` or `~/bin`. You'll need to add this new directory to your path ([macOS or Linux](https://linuxize.com/post/how-to-add-directory-to-path-in-linux/), [Windows](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)). Using a new directory you create in your home directory (e.g. `~/bin`) can be a good way to work around administrative permissions but don't forget to update your `$PATH` so that when your operating system looks for packages it knows to look in your new directory.


### Install sf6vid using `go install` (easiest, requires installing more things)

[Go](https://go.dev/) is the programming language used to build this software (version 1.20). 

Your computer will have the `go` command available if you [download and install](https://go.dev/dl/) the development tools for Go lang development, which is required to use these `go install` instructions.

If you use Go and would like to install it with `go install` you can do the following:

    go install github.com/techygrrrl/sf6vid@latest

These are the instructions I prefer personally as I have the Go lang tooling set up on both computers.


## Updating

### Manual installs

If you installed manually, see the uninstallation directions below to uninstall first before re-installing.


### Installs using `go install`

If you installed with `go install`, you can run a command with the specific version number to update to that specific version and bypass the `@latest` cache:

    go install github.com/techygrrrl/sf6vid@0.2.1

Or learn about how to use the cache with the command `go help cache`.

You can see all the available version numbers on the [releases page](https://github.com/techygrrrl/sf6vid/releases).


### Uninstalling

Remove the binary from wherever you installed it.

If you installed it with `go install`, you can find the binary by opening your Go path and deleting the binary.

    open $GOPATH

You can also delete the binary directly from the Go path:

    rm $GOPATH/bin/sf6vid


## Usage

### Video

I've made a [video demonstrating how to use the tool](https://www.youtube.com/watch?v=81e67BZdpec).


### Commands

See the commands below (they're the same as in the app when you run `sf6vid --help` and `sf6vid censor --help`. 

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