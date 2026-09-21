# cli.py

[← Back to Home](Home)

Two functions, defining the command-line interface. No detection or capture logic lives here.

## `build_arg_parser()`

Constructs (but does not invoke) the `argparse.ArgumentParser`, defining every flag PortGuard accepts — see [Installation & Usage](Installation-and-Usage) for the full flag table.

**Returns:** a configured `ArgumentParser` instance.

## `parse_args(argv=None)`

Parses command-line arguments using `build_arg_parser()`.

**Arguments:**
- `argv` — a list of argument strings, or `None` to read from `sys.argv`

**Returns:** the parsed `args` (a `Namespace` object), used throughout [main.py](Main).

## Role in the system

Accepting `argv` as an explicit parameter (rather than always reading real `sys.argv`) is what makes this module testable — tests can call `parse_args(["-n", "25"])` directly, with a known input and a known expected output, without needing to touch the actual command line at all.

---
[← Back to Home](Home)
