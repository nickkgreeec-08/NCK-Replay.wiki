OpCodes are the heart of NRS, they are the very thing your macro runs on.  
Heres a list of every existing OpCode:
| OpCode   | Description                      |
|----------|----------------------------------|
| MOV      | Moves Cursor                     |
| CLICK    | Clicks                           |
| KEY      | Presses a single key or keybind  |
| TYPE     | Types a given string             |
| WAIT     | Wait a couple seconds            |

Every OpCode has one common argument and it's the first one, that being when the OpCode will start.  
At the Start of your macro a stopwatch silently starts at 0, so lets say our macro looks like this:  
```
MOV 1 50 50 0.5
```
Once that stopwatch reaches 1 second MOV will trigger, and move the cursor to (50, 50).