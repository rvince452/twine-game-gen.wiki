# Twine Game Demo Wiki

I have been playing around with [Twine](https://twinery.org/) as a platform for text game development. I have looked at many other platforms including Choicescript, squiffy and Renpy. I like Twine as i can edit in a text editor and can leverage other tools to write/modify those entries.

I like the Twine UI though I find it a little awkward to move between the various tabs. I do like being able to see/modify a graphical representation of the various passages. One problem with that is that is becomes hard to find the correct passage and sometimes a passage does not make sense in the visual.

Also, sometimes I made some changes which then caused the game to break/fail but I didn't have an easy way to do a difference...

I decided to try separating the passages in separate twee files (twee file is basically just a text file holding one or more passages) and then use [Tweego](https://www.motoslave.net/tweego/) to combine those files together into the game. This allows me to group passages by file, and to name those files descriptively. Tweego will add the passages together for me and it will also handle the javascript and css files.

Next, I use Visual Code to let me view/edit the various twee files; Code has great search and search/replace tools as well.  Code even has an extension for .twee files so it can show me mistakes. Even better, I have Copilot on my system and that integrates with Code so now I have Copilot to answer questions about Twine/Sugarcube (I am using the Sugarcube variant of Twine) and even edit my files. That can be a very good thing as well as very irritating thing btw.

Finally, I had Copilot integrate my project with Github. So now I have source control on all the files and Github even builds the game for me (though I can build locally as well).

This repo tracks my progress in developing a general Twine game leveraging Tweego/Github. It is 'general' in the sense that I will place my general design patterns here and use this repo as a base for new, more complex games.

As I have Copilot, I am playing with making it do as much works as possible. For example, I prompted Copilot like this:

    Look through all the twee files and collect all passages that are not referenced or included by any other passage. Then place them in 99_unused.twee.

See my Sugarcube patterns here:
[[Twine‐Sugarcube-Cookbook]]

Visual Code Extensions
GitHub Actions
Twee 3 Language Tools

Development Iterations:
1. [[Iteration 1]]
1. [[Iteration 2]]
1. [[Iteration 3]]




