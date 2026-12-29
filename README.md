# AST Weekly Class Practicals

My weekly Python testing exercises using **pytest**.

**Author:** Paing

## Contents

| Folder | Topic | What is practised |
|---|---|---|
| `week1` | pytest basics | First tests, calculator, Roman numeral converter |
| `week2` | Writing good tests | Independent tests, clear names, boundary and negative tests |
| `week3` | Assertions and test classes | Lists, dictionaries, sets, decimals (`approx`), shopping cart |
| `week4` | Markers and fixtures | `smoke`, `skip`, `xfail`, `pytest.ini`, setup and teardown, fixture scope |
| `week5_param-lab` | Parametrized testing | `parametrize`, test IDs, data from CSV and JSON files |
| `week6_mock_test` | Mocking | `Mock`, `patch`, `side_effect`, checking calls, retry logic |
| `week7_Coverage` | Code coverage | Line and branch coverage, `.coveragerc` |

## Requirements

- Python 3.8 or newer
- pytest
- pytest-cov (for week 7)

```bash
pip install pytest pytest-cov
```

## How to run the tests

Run each week **from inside its own folder**. Some file names repeat between weeks, and some tests read files from the current folder.

```bash
cd week1
python -m pytest -v
```

Go back with `cd ..`, then do the same for the next week.

### Week 4

`test_strict.py` uses a marker that is not registered, so `--strict-markers` reports an error. To run all the other tests:

```bash
cd week4
python -m pytest --ignore=test_strict.py
```

To run only the smoke tests:

```bash
python -m pytest -m smoke --ignore=test_strict.py
```

### Week 7 (coverage)

```bash
cd week7_Coverage
python -m pytest --cov --cov-report=term-missing
```

## Expected results

| Folder | Result |
|---|---|
| `week1` | 20 passed |
| `week2` | 24 passed |
| `week3` | 18 passed |
| `week4` (without `test_strict.py`) | 28 passed, 1 skipped, 1 xfailed, 1 xpassed |
| `week5_param-lab` | 57 passed, 1 xfailed |
| `week6_mock_test` | 22 passed |
| `week7_Coverage` | 14 passed |

`skipped`, `xfailed` and `xpassed` come from the marker exercises and are not errors.
