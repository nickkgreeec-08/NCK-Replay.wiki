# MOV

`MOV` is one of the most commonly used OpCodes in NRS. As the name implies, `MOV` moves the cursor to specified screen coordinates over a specified duration.

The syntax is:

```text
MOV 0 50 50 0.5
```

In this example, the `MOV` OpCode starts at **0 seconds**, which is common to every OpCode currently supported by NRS.

The next two arguments specify the cursor's destination coordinates:

* `50` → X coordinate
* `50` → Y coordinate

The final argument specifies how long the movement should take, in seconds.

So:

```text
MOV 0 50 50 0.5
```

means:

> At `0` seconds, move the cursor to `(50, 50)` over `0.5` seconds.
