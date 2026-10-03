MOV is one of the most used OpCodes in NRS.
MOV, (as the name implies) moves the cursor to specified coordinates on the screen in a specific duration

It's pretty simple, the syntax looks like this:
```NCK Replay System
MOV 0 50 50 0.5
```
In the example above the MOV OpCode starts at 0 seconds (first Argument) which is common to every OpCode currently in NRS.  
Then the next two numbers hint at where the cursor will move (In the example it moves to 50 50, which is in the upper left corner)  
And the last number specifies how long it will take for it to move.