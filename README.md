# shortuuid-blood: a port of the Python library shortuuid in Blood

shortuuid-blood is an independent port of part of the Python library [shortuuid](https://github.com/skorokithakis/shortuuid) 1.0.13 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: short, readable text for UUIDs. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

The `ShortUUID` class and the functions of the module. `encode` and `decode` run in Blood

**Limits:** ASCII alphabets only. Random numbers and new UUIDs still come from Python. No Django field and no command line tool.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/shortuuid-blood.git
cd shortuuid-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("shortuuid")
```

## Tests

3 tests in Blood, and 453 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode 500 UUIDs | 1.78 | 1.18 | 1.5 times faster |
| Decode 500 texts | 4.84 | 1.68 | 2.9 times faster |
| New UUID from a name | 0.00798 | 0.00704 | 1.1 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can shortuuid-blood replace the Python library shortuuid?

Only for the part it covers: The `ShortUUID` class and the functions of the module. `encode` and `decode` run in Blood. ASCII alphabets only. Random numbers and new UUIDs still come from Python. No Django field and no command line tool. For input it does not cover it stops with an error. You build it yourself, and importing shortuuid still loads the original.

### Is shortuuid-blood faster than shortuuid?

In the main task (Encode 500 UUIDs) this project measured 1.78 ms for the original and 1.18 ms for the Blood version, which is 1.5 times faster. No measured task was slower.

### Does shortuuid-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
