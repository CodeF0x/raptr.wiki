⚠️ Everything on this page regarding Cargo and snapcraft does not work yet!

### Chapters

### Installing on Linux
* [Installing on Linux](https://github.com/CodeF0x/raptr/wiki/Installation#installing-on-linux)
* [Installing on MacOS](https://github.com/CodeF0x/raptr/wiki/Installation#installing-on-macos)
* [Installing on Windows](https://github.com/CodeF0x/raptr/wiki/Installation#installing-on-windows)
* [Installing on any other system](https://github.com/CodeF0x/raptr/wiki/Installation#installing-on-any-other-system)

You can install raptr via [snapcraft](https://snapcraft.io):
```shell
$ sudo snap install raptr
```

Or via [Rust's](https://rust-lang.org) [Cargo](https://doc.rust-lang.org/cargo/)
```shell
$ cargo install raptr
```

### Installing on MacOS

The easiest way is [Cargo](https://doc.rust-lang.org/cargo/):
```shell
$ cargo install raptr
```

Or download the [pre-built binary](https://github.com/CodeF0x/raptr/releases/latest) and add it to your path.
Open the config file of the shell you are using. In this case, bash:
```shell
$ nano ~/.bash_profile
```

Add the path to your downloaded raptr binary to the PATH variable:
```
export PATH="/path/to/raptr/:$PATH"
```

Save and exit the file. Open a new terminal and you're good to go!

### Installing on Windows

The easiest way is again [Cargo](https://doc.rust-lang.org/cargo/):
```powershell
> cargo install raptr
```

Alternatively, download the [pre-built binary](https://github.com/CodeF0x/raptr/releases/latest) and add the location to your PATH variable (assuming you are using Windows 10:
* right-click on the Windows icon on the bottom left corner
* click "System"
* click "Advanced System Settings"
* click "Environment Variables"
* select the PATH variable and click "edit"
* click "New" and add the path to the raptr executable to the list
* click "OK" a few times and confirm
* enjoy!

### Installing on any other system:

Compile it yourself. You need to have [Rust](https://rust-lang.org) and [Git](https://git-scm.com/) installed on your system:

```shell
$ git clone https://github.com/CodeF0x/raptr
$ cd raptr
$ cargo build --release
```

The resulting binary will be in the `./target/release` directory.

