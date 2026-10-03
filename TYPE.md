# TYPE

`TYPE` is basically `KEY`, but for typing text instead of individual keys or keybinds.

### Syntax

```text id="z4n8rq"
TYPE 0 Hello! i love NRS!
```

The first argument is the timestamp at which the OpCode will run.

Unlike most commands that accept a specific argument, `TYPE` does not require string formatting or quotation marks.

Everything after the first argument is treated as text and typed through the keyboard.

For example:

```text id="w1c6p3"
TYPE 2 Hello, world!
```

At **2 seconds**, NRS will type:

```text id="m3s8qa"
Hello, world!
```

> **NOTE:** The current `TYPE` implementation can be buggy. If you encounter a problem, [open an issue](https://github.com/nickkgreeec-08/NCK-Replay/issues).

Want to contribute a fix or improvement? Feel free to **file a pull request**!