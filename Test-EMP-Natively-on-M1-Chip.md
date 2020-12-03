The latest version of EMP supports x86 and ARM. Here is the instruction to try it out on M1 chip of apple. Ubuntu on ARM can run directly using the normal installation procedure

1. Install brew
Brew does not fully support ARM yet, but good enough for EMP to run for now. Following https://docs.brew.sh/Installation:
  a. `cd /opt`
  b. `mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew`
  c. add `/opt/homebrew/bin` and `/opt/homebrew/opt` to `/etc/paths`
  d. `brew update && brew install openssl`

2. Install CMake. (`cmake` will be supported by `brew` soon, by that point, this step can be skipped)
  a. Download the latest version of `cmake` https://cmake.org/download/
  b. untar it and run `./configure && make` then `make install`

3. To install `emp-tool`. (Other repos are similar. emp-ot, emp-sh2pc, emp-ag2pc are all supported right now)
  a. `git clone https://github.com/emp-toolkit/emp-tool.git`
  b. `cmake -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl .`
  c. `make`