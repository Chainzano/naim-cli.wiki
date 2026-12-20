1. Read the `commit` field in the [library lock](https://github.com/Chainzano/naim-cli/blob/main/library.lock.json).
2. Check out that commit in [NAIM Core](https://github.com/Chainzano/naim-node). Follow the [Linux SDK instructions](https://github.com/Chainzano/naim-node#build-the-linux-sdk) to build, test, and pack the SDK.
3. Install CMake, Ninja, and Python 3 for the CLI build. Set `CXX` to the compiler used for the SDK. Build on the same architecture.
4. From the NAIM CLI repository, build and test. Replace `/path/to/packed-sdk` with the path to the packed SDK.

```bash
scripts/build-with-library.sh /path/to/packed-sdk
ctest --test-dir build --output-on-failure
./build/naim-cli --version
```

If the build reports a mismatch, check the compiler, architecture, and SDK commit. The [SDK check](https://github.com/Chainzano/naim-cli/blob/main/scripts/check-library.sh) compares the package manifest with the CLI requirements.
