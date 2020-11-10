**NOTE:** The Linux build is still under development on another fork, and is currently being drafted to merge (see [PR #486](https://github.com/mastercomfig/team-comtress-2/pull/486)) - don't expect stability of any kind. **Make sure to pull HurricanePootis's fork, specifically the `vphysics-rev` branch.**

Building has been successful on Ubuntu/Debian and Arch/Arch-based distros. Other distros haven't been tested, so expect to do some fixing.
#
### Dependencies (libraries must be i686/lib32):

* make
* GCC (or LLVM/clang)
* automake
* autoconf

#### Libraries:

* libunwind
* glibc
* freetype2
* fontconfig
* libGL (should be provided by graphics drivers on all distros)
* libX11
* openal
* libncurses
* libcurl-gnutls

##### Easy Install For Arch Based Distros:

  ```sh
  sudo pacman -S base-devel gcc binutils automake autoconf lib32-libunwind lib32-glibc lib32-freetype2 lib32-fontconfig lib32-mesa lib32-libx11 lib32-libglvnd lib32-openal lib32-ncurses lib32-libcurl-gnutls
  ```

##### Easy Install For Debian Based Distros:

  ```sh
  sudo apt install autoconf automake build-essential fontconfig:i386 g++-multilib libcurl4-gnutls-dev:i386 libfontconfig1:i386 libfontconfig1-dev:i386 libfreetype-dev:i386 libncurses-dev:i386 libopenal-dev:i386 libopenal1:i386 libunwind-dev libunwind-dev:i386 libx11-dev:i386 mesa-common-dev:i386
  ```
  *Note: If you get an error in compiling due to `-lcurl-gnutls` being missing, you need a symlink*:
  ```sh
  sudo ln -s /usr/lib32/libcurl-gnutls.so.4 /usr/lib32/libcurl-gnutls.so
  ```

*This occurs on Arch/pacman based distros as far as we know.*

### Instructions:

0. Make sure the path leading up to `team-comtress-2` has no spaces in it. This will lead to errors compiling the third party libraries.
1. Prepare for unforeseen consequences; crashes during compilation aren't common but should be expected. Make sure you're able to scroll back so you can grab error information, as it can keep spewing out info after the exact error.
2. Run `./build.sh` to compile. This can take any amount of time; it took 20 minutes on a Ryzen 5 1600. You can pass `-l` to build with clang, `-c number` to change amount of cores used (defaults to max), `-d` or `-dd` to build with varying levels of debug, and `-r` to build with Steam Runtime (not working yet).
3. To make sure it compiled correctly, run it again. If you see no errors, then it compiled. **Success!**
4. Run `./link.sh` to symlink your TF2 assets into the `../game` folder.
5. In the main repository directory, run `./run.sh` to launch the game. If you have mangohud installed, this will also inject it.


Bug reports are appreciated! Please send a full backtrace by running with LLDB and crashing - `run.sh -d` will launch lldb with the game. Once in LLDB at the terminal, enter `r` at the `(lldb)` prompt to run the game, then reproduce the crash. The game should freeze instead of quitting and in your terminal, LLDB should say what the error was, and be at another prompt. type `bt` to get a backtrace, and put it in an issue on HurricanePootis's fork with how you got there.

Also: Build time in seconds should be reported after `build.sh` is done the first time you run it (the first line should say `real` then a number). Reporting your successful build time with your hardware in an issue (if you need to make one) could also be helpful.
