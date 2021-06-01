This system is used for the tutorial that guides the player on their first playthrough.
It uses the TutorialManager and MonologueVisualizer scripts, and lots of spread out if statements across many other scripts to advance the tutorial steps.
At its core, it uses the TutorialState enum to keep track of its current state, and then delegates the various happenings in the tutorial via the switch case in the AdvanceTutorial method.
The showing of the text is done via the MonologueVisualizers method VisualizeText, which not only creates the visualization, but also returns an estimate time this visual will take to display, meaning that it can be used in nested calls in a delay variable.

MonologueVisualizer:
- WaitThenSplit: this method waits for a single frame to account for TextMeshPro taking a while to generate the TextInfo. Then it uses the ellipsis overflow to determine cutoff points for the string so that it can start with the next bit after finishing 2 lines of text. It then starts the TypewriterStyleReveal coroutine.
- TypewriterStyleReveal: This uses a while loop to run through the previously created text fragments. A new character in the string is revealed every 0.05 seconds by setting the alphavalue of its vertexcolours to full instead of the previously set invisible value.