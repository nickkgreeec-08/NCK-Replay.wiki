# CLICK

`CLICK`, as the name implies, clicks at the current cursor coordinates.

But there's more to it than just that.

### Syntax

```text id="xqv6pj"
CLICK 0 LEFT
```

The first argument is common to all OpCodes and specifies when the OpCode will run.

> For more detailed information about the first argument, see [[OpCodes](https://github.com/nickkgreeec-08/NCK-Replay/wiki/OpCodes)](https://github.com/nickkgreeec-08/NCK-Replay/wiki/OpCodes).

The second argument specifies which mouse button will be clicked.

Currently supported buttons are:

* `LEFT`
* `RIGHT`
* `MIDDLE`

Anything else will cause an error.

For example:

```text id="2l4z3w"
CLICK 5 RIGHT
```

At **5 seconds**, NRS will right-click at the cursor's current coordinates.