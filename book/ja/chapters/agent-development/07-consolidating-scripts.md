# Turning a manual check into a test {#agent-script-workshop}

**Before you start.** In your terminal, switch to the directory containing the working `orders.py`. Python 3 includes `unittest`. You only need `sh` for the [comparison with legacy scripts](#agent-script-inventory).

You checked A-17 in both stores. After the next edit, you or an agent in a fresh session will need the same commands and expected statuses. Turn them into a check you can run from the project root.

## Four cases in one file {#agent-script-parity}

Save the `test_orders.py` below next to the working [orders.py](#agent-order-example) and run `python3 -m unittest -v test_orders` in that directory. Each test runs the operator’s actual command. All four use `check_lookup` to check the result, supplying their own store, number, and expectations. An exit code of 1 from `orders.py` is expected for a missing order. If the program returns that code and prints “Order not found,” the test passes.

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "Ready for pickup", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "Shipped", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "Being packed", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "Order not found", 1)
```

All four tests pass on the working version. Two fail with the original bug: Passage gets the other store’s status for A-17, and B-04 is found outside the selected store. In the next chapter, [make these checks part of the project harness](#agent-harness-growth).

!!! analogy "Everyday analogy"
    After replacing a hotel lock, try two key cards. The guest’s card should open the door, and the neighboring guest’s card should leave it locked. Trying only the first card would miss a lock that opens for everyone. In the lookup tests, B-04 must be found in Depot and produce “Order not found” in Passage.

## If the project already has one-off scripts {#agent-script-inventory}

This example uses a POSIX `sh` shell. Suppose support wrote separate checks for Depot and Passage over the past month. Compare them with the first two tests above.

Here are the two scripts from the working directory. Save them next to `orders.py`. The first, `check-depot.sh`, checks a number entered in lowercase with spaces around it.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Ready for pickup" ]
```

The second, `check-passage.sh`, checks the other store.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Shipped" ]
```

Run `sh check-depot.sh` and immediately check `echo $?`. Repeat for `check-passage.sh`. On the working version, both checks are silent and exit with code 0. If the lookup compares only the order number, the Depot check still passes and the Passage check returns 1.

The old scripts exercise the same command with different data. In `test_orders.py`, `check_lookup` handles the shared invocation. Two separate tests preserve the original expectations. Two more cover whitespace in stored data and a miss at the selected store.

**Checking for extra spaces.** The `$(...)` substitution in `sh` removes trailing newlines and preserves spaces. For this output, Python’s `rstrip("\n")` does the same. In a copy of `orders.py`, replace `print(status)` with `print("  " + status + "  ")`. The Depot script exits with 1 and three status checks fail in the combined suite. Using `strip()` would hide the defect. Return to the working version for the next steps.

Before replacing the scripts, run the old and new checks against the same data, including a version with a known defect. If an old script exercised a real service, keep that integration check as well. Switch CI and other callers to the common command after comparing the results.
