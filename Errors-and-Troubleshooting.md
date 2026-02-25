### `command not found: pbench`

PBench is not on your PATH. Either use `./pbench` (from the repo directory), or run `sudo make install` to install it to `/usr/local/bin/pbench`.

### `exec format error: ./pbench`

The binary was compiled for a different OS or architecture. Run `make clean && make pbench` on your machine to build the correct binary.