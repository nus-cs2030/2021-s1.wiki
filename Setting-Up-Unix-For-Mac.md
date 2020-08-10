# Setting Up Unix Computing Environment on macOS

Credits: [Unix Workshop AY2020/21](https://nus-unix-workshop.github.io/2021-s1/mac/)

macOS is a Unix-based operating system. Not setup is required.

To access the Unix command line interface, hit <kbd>F4</kbd> to access LaunchPad, and type `Terminal` followed by  <kbd>enter</kbd> .

### Install Command Line Development Tool

Run

```Bash
xcode-select --install
```

to install a set of command-line tools used for software development in macOS.

### Install Homebrew

[Homebrew](https://brew.sh/) is a command-line software manager for macOS.

If you have not installed Homebrew before, paste the following into your shell to install it.

```Bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

### Install `wget`

`wget` is a useful tool to download files from the Internet. You can
install `wget` using Homebrew:

```
$ brew install wget
```
