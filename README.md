# deuces-blood: a port of the Python library deuces in Blood

deuces-blood is an independent port of part of the Python library [deuces](https://github.com/worldveil/deuces) 0.2.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: ranking poker hands of 5 to 7 cards. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Evaluator` with `evaluate`, `get_rank_class`, `class_to_string` and `get_five_card_rank_percentage`, and the parts of `Card` that make, name and take apart cards

**Limits:** No `Deck`, `hand_summary`, `LookupTable` or printing of cards. Ranks are computed instead of looked up, so an evaluator is ready at once. `evaluate_many` is an extra that deuces does not have. The library treys is a newer version of deuces and has a port too.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/deuces-blood.git
cd deuces-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("deuces")
```

## Tests

4 tests in Blood, and 448 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 hands of 7 cards | 3.21 | 0.354 | 9.1 times faster |
| 200 hands of 6 cards | 0.875 | 0.23 | 3.8 times faster |
| 200 hands of 5 cards | 0.155 | 0.225 | 1.5 times slower |
| 200 hands of 7 cards with the extra batch function | 2.91 | 0.144 | 20 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can deuces-blood replace the Python library deuces?

Only for the part it covers: `Evaluator` with `evaluate`, `get_rank_class`, `class_to_string` and `get_five_card_rank_percentage`, and the parts of `Card` that make, name and take apart cards. No `Deck`, `hand_summary`, `LookupTable` or printing of cards. Ranks are computed instead of looked up, so an evaluator is ready at once. `evaluate_many` is an extra that deuces does not have. The library treys is a newer version of deuces and has a port too. For input it does not cover it stops with an error. You build it yourself, and importing deuces still loads the original.

### Is deuces-blood faster than deuces?

In the main task (200 hands of 7 cards) this project measured 3.21 ms for the original and 0.354 ms for the Blood version, which is 9.1 times faster. 1 of the 4 measured tasks was slower.

### Does deuces-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
