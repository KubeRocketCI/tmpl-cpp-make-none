# tmpl-cpp-make-none

KubeRocketCI template for a small HTTP server written in C++, built with make.

It starts a [GNU libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) server on port 8080 and includes unit tests.

## Stack

| Component | Version |
|---|---|
| Language | C++17 (GCC) |
| Build tool | make |
| HTTP library | libmicrohttpd, prebuilt for Linux x86_64 in `lib/` |
| Unit tests | a small test runner in `tests/test_main.cpp` |
| Runtime image | `ubuntu:24.04` |

## Build and test

You need `build-essential` on Linux x86_64.

```bash
make build        # compile into target/app
make test         # compile and run the unit tests
make clean
```

## Run

```bash
LD_LIBRARY_PATH=lib ./target/app
```

## Docker

The Dockerfile copies the compiled `target/app` and the bundled library, so build first:

```bash
docker build -t tmpl-cpp-make-none .
docker run --rm -p 8080:8080 tmpl-cpp-make-none
```

## Notes

- The libmicrohttpd binaries are committed to the repository, so this template builds on Linux x86_64 only.

## License

Apache License 2.0, see [LICENSE](LICENSE). libmicrohttpd and Unity keep their own licenses.
