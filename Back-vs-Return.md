# Back vs Return Macro
```
<<back>>
<<return>>
```
## Short advice
1. **back** is essentially an 'undo'. Not only passage history but variable state. 
1. **return** means 'go back to the 'previous passage'. It can be handy but make sure you understand all the possibilities for 'previous passage'

## Example
You have 3 passages: START, A and B. You can go from START to A; from A to B.
You have a variable named COUNT. COUNT is initialized as 0 and is increased by 1 when you enter any of those 3 passages

```
:: A
<<set $COUNT +1>>
<<back>>
<<return>>
[[B]]
```


| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 1        | START    | n/a          |
| 2        | A        | START        |
| 3        | B        | A            |

Use back macro starting in B and then in A
| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 2        | A        | START        |
| 1        | START    | n/a          |


Use return macro starting in B and then in A
| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 3        | A        | B            |
| 4        | B        | A            |
| 5        | A        | B            |
Note - you are trapped between A and B
