This is the currently used menu implementation in the game.
It is largely untested at the time of writing and still has some issues (which will require testing in the future).
It uses the FolderMenu script, and the MenuCabinet object.
The basic functionality is that the player can hover of ther various folders and the drawer itself, which will then (through use of a raycast, a layer mask, and colliders) select the corresponding object. This selection is shown by the folder slightly rising, or the drawer starting to close.
Player input through mouse click then takes an action depending on the currently selected folder.
The core of this functionality is the Queue of integers called _sequence. This Queue keeps track of the player interactions in order of occurance to ensure that they are executed in order to avoid faulty behaviour. Originally a LeanTween sequence was intended to be used here, but that is a functionality which is mildly broken at the best of times and was thus replaced by this manual approach.

- Sequence: this Queue of integers tracks the players actions. Each of the folders and the drawer are referenced by their index from the _folders array +1 (this +1 is to make the sanitization easier). The index is negativ for unfocussing the object and positiv for focussing on it. Before use this Queue is sanitized, meaning duplicate and redudant calls (such as open then close the drawer) are discarded. With the method PrioritizeInSequence a given action can be moved to the front of the Queue.

- SlideAudioMenuPiece(int index, bool isSlidingIn): This method is used to enable the animation which displays the audio menu by sliding 3 seperate pages into place. This was originally intended to use LeanTween, but that was giving us trouble because of the objects RectTransforms (presumably...), so a manual approach was chosen instead.

- ExecuteSequence: this coroutine executes the corresponding actions according to the _sequence. Before each iteration, the Queue is sanitized.
