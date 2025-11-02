# Twine Game Demo Wiki

I have been playing around with [Twine](https://twinery.org/) as a platform for text game development. I have looked at many other platforms including Choicescript, squiffy and Renpy. I like Twine as i can edit in a text editor and can leverage other tools to write/modify those entries.

I like the Twine UI though I find it a little awkward to move between the various tabs. I do like being able to see/modify a graphical representation of the various passages. One problem with that is that is becomes hard to find the correct passage and sometimes a passage does not make sense in the visual.

Also, sometimes I made some changes and the game broke and I didn't have an easy way to do a difference...

I decided to try separating the passages in separate twee files (twee file is basically just a text file holding one or more passages) and then use [Tweego](https://www.motoslave.net/tweego/) to combine those files together into the game. 

Next, I use Visual Code to show me all the files and it has great search and search/replace. Code has an extension for .twee files so it can show me mistakes. Even better, I have Copilot on my system and that integrates with Code so now I have Copilot to answer questions and even edit my files. That can be a very good thing as well as very irritating thing btw.

Finally, I had Copilot integrate my project with Github. So now I have source control on all the files and Github even builds the game for me (though I can build locally as well).

For example, I prompted Copilot like this:

    Look through all the twee files and collect all passages that are not referenced or included by any other passage. Then place them in 99_unused.twee.

[[Twine‐Sugarcube-Cookbook]]



