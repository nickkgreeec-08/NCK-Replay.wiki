# KEY

`KEY` is probably used less than `MOV` or `CLICK`, but it's still necessary when using keybinds and hotkeys such as `CTRL+A` or `CTRL+C`.

### Syntax

```text id="6p7x4m"
KEY 0 CTRL+A
```

The first argument is the timestamp at which the OpCode will run.

The second argument is the actual key or keybind that will be pressed.

Some examples are:

* `CTRL+A`
* `CTRL+C`
* `CTRL+V`

For example:

```text id="k9v2e1"
KEY 3 CTRL+C
```

At **3 seconds**, NRS will press `CTRL+C`.

> **NOTE:** If you encounter an error with a key or keybind that should be valid, feel free to [[open an issue](https://github.com/nickkgreeec-08/NCK-Replay/issues)](https://github.com/nickkgreeec-08/NCK-Replay/issues). **Make sure you're using the latest version of NRS first!**