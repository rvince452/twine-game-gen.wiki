# Iteration 3
1. Use AI to generate a better banner picture (an old door to represent choices)
1. Debug panel to show current passage, shown only when debug flag is activated
1. Footer panel - empty for now
1. Speaker box - when a character is speaking, put their text in a box that is labeled with their name.
1. Handling annoying line breaks 
1. Add inventory macros and split into separate files
1. Change Visual Code settings so that word wrap is on as a default

<img width="1736" height="791" alt="image" src="https://github.com/user-attachments/assets/bdaba92c-e397-46e2-9b6c-50af38f14d3a" />

<img width="1252" height="778" alt="image" src="https://github.com/user-attachments/assets/d022cebc-eb9f-4e1f-8c27-184a09e2e2c8" />



Use AI to generate a better banner picture (an old door to represent choices)
## Use AI to generate a better banner picture (an old door to represent choices)
I asked ChatGPT to create a picture of a door with an old wooden door with a peephole. I resized that to use as my new game banner. Looks much better, right?

## Footer panel - empty for now
## Debug panel to show current passage, shown only when debug flag is activated
In debugging Twine, it is VERY helpful to know the name of the current passage, so I add that to the passage footer along with a flag to specify if debugging is on or not (set in :: StoryInit). I'm also debugging a variable named $hour which I intend to track 'game time'.
The variables are initialized in ::StoryInit
```
:: StoryInit {"position":"1800,425","size":"100,200"}


<<set $debug to true>>
<<set $inventory to []>>
<<set $hour to 0>>
```

Using a variable to control debugging allows me to easily turn on/off debugging.

Here is the footer. It is only used for debugging right now. I'm not inserting anything for the game itself  - not yet anyway.
```
:: PassageFooter {"position":"200,0","size":"100,100"}
<<if $debug is true>>\
<div style="border:1px solid #33C; padding:8px; margin:6px 0; border-radius:4px;"> \
<<print "DEBUG hour:" + $hour + " passage:" + passage()>>
</div>\
```

## Speaker box - when a character is speaking, put their text in a box that is labeled with their name.
When a character speaks, I want to be clear as to who is speaking and what they are saying. Many games do something similar. See the example below. To support this:
* See the macros under the game\scripts folder. There is a function named "makeSpeakerMacro". It will allow me to create macros for my various speakers. But in this iteration, I have only a speaker named "Voice" which is meant to be a mysterious voice that you here.
* For each character, you would call makeSpeakerMacro with the name of the character and the name of the matching macro.

Declare for speaker named 'Voice'
```
makeSpeakerMacro("voice", "Voice")
```

Usage:
```
<<voice>>
You are at the start of the game. But nowhere to go except to follow the road
<</voice>>
```
Display in Game:
<img width="1767" height="166" alt="image" src="https://github.com/user-attachments/assets/30975381-556a-463b-ab39-05c4eb7ef14e" />


## Handling annoying line breaks 
## Add inventory macros and split into separate files
## Change Visual Code settings so that word wrap is on as a default