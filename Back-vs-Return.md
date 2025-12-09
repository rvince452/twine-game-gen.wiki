# Back vs Return Macro
<img width="1347" height="457" alt="image" src="https://github.com/user-attachments/assets/b8aa38b2-b280-4d91-bb76-1d2331fca1cc" />

```
<<back>>
<<return>>
```
## Explanation and Advice
1. **back** is essentially an 'undo'. This command will undo not only passage history but variable state. Use this only if you really mean 'undo'. Most Twine games have a 'back' arrow in the left panel that will allow the user to perform multiple undos but this can cause problems. See explanation below.
ADVICE - do not use back unless you really mean 'undo'. For example: 'You have died, press back to go back to the previous screen and try a different option'
1. **return** means 'go back to the 'previous passage'. It can be handy but make sure you understand all the possibilities for 'previous passage' including any links introduced by a menu/footer.
ADVICE - return seems like a shortcut to having to code a link to the previous passage but it can be tricky to use as explained below. I try to avoid it.

## Example
You have 3 passages: START, A and B. You can go from START to A; from A to B.
You have a variable named COUNT. COUNT is initialized as 0 and is increased by 1 when you enter any of those 3 passages

```
:: START
<<set $COUNT +1>>
<<back>>
<<return>>
[[A]]

:: A
<<set $COUNT +1>>
<<back>>
<<return>>
[[B]]

:: B
<<set $COUNT +1>>
<<back>>
<<return>>
```

Go from START to A to B. You should note the following:
| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 1        | START    | n/a          |
| 2        | A        | START        |
| 3        | B        | A            |
As you went from START to B, the "previous passage" makes sense. It refers to the passage you were in previously.

BACK EXAMPLE: Use back macro starting in B and then in A. You should end up in START
| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 2        | A        | START        |
| 1        | START    | n/a          |

You can see that back acted like an UNDO. The COUNT/Passage and Previous Passage were reset to as they were. Previous Passage doesn't make sense because it is reverting you to a previous state.

RETURN EXAMPLE
Now, again, go from START to A to B. The COUNT will be at 3. Now use the return macros starting in B and then in A. 
| COUNT    | Passage  | Prev Passage |
|----------|----------|--------------|
| 4        | A        | B            |
| 5        | B        | A            |
| 6        | A        | B            |
First, note that COUNT keeps increasing. Each time you move to a different passage the count is increased. Return does not undo state, it simply takes you back to the previous passage. But note what happens at step 5 - you are trapped! Return oscillates between A and B. 

I've decided to avoid return, but initially I was using it in a few cases:
1. In a dead-end object (like a closet or looking in a jar) - I mean a passage that has no other exits - in those cases I use a single return to let them go back. This is also a way to use a generic passage in multiple places. For example, I could have a single closet passage and include a link to it from all of the bedrooms (since each bedroom should have a closet).
1. When you have normal links but want the user to be able to easily choose the link that takes them back. For example, imagine a hallway that links to 4 bedrooms (4 links). When the user steps into the hallway from a bedroom, they are presented with 4 links and they can choose the bedroom they want - but you might also allow a return macro to make it easier for them to go back to the bedroom where they were.

## WARNINGS
The return macro can cause problems if you don't understand all the ways to navigate from a passage. For example, let's say you are in a dead-end closet and code a simple return. What would happen if you let the user open an Inventory passage and return from that? Now the return will go back to Inventory. My sample code has a menu on the left side and it can cause that issue.




