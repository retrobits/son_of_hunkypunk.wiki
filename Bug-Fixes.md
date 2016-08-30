##1. Fonts are greyed out

The issue is to be found [here](https://github.com/retrobits/son_of_hunkypunk/issues/24). In short: because of TextOverflow errors, the setting of fonts was purposely disable by the developer. Now there are 20+ Fonts available to the user to choose from.

Explanation: A normal `setTypeface(typeface)` in the respective view constructor leads to nothing but specifying the size of the expected characters, and not setting them. The overflow was visible, when the size of the characters of the previous(default) and the new font were very different. Because styles are used, they have their own typeface which is not being changed from the constructor and remains the same. Only the letters are being measured differently.

Solution: When it comes to the TextView, modify the typeface of the style and not the typeface of the constructor, which has no actual effect, except leading to overflow bugs as described above.

##2. Pasting in the main view

The issue is to be found [here](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/41). This bug has been found in the process of developing the TypeToCopy feature. The first solution used the presented clipboard memory and the built-in `paste` function. A single faulty paste outside the command view would result in deleting/overwriting the whole text view, because the view was editable (even though being `TextView` and not `EditText`). The solution was to make the view a read-only one. For more details, see the issue at the beginning and the comment to it. 

##3. Theatre minimum screen bug

The issue is to be found [here](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/11). The game was not playable for devices with small screens. The bug was evident when in portrait mode. Switching to landscape mode would fix it upon start for the ongoing play instances. However, the problem was that this was nowhere mentioned and the user had no chance to really know how to fix it, except guessing. Now, there is a dialog window which notifies the user that his screen is too small to play the game in this screen mode. A convenient `apply` button is there, which upon pressing fixes the problem quite elegantly. This message comes only when the game is started for first time or is being restarted, i.e. there is no progress and saved data.

##4. Selector Bug

Adding it here, because of strong suspicions that it was persistent before too. The issue to it: [here](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/51). For some reason, neither `setSelection()`, nor `append()` succeed to set the selector for long time. It jumps to position `0` as soon as the Editable is being refreshed. 

Workaround: The fix involves the method `onSelectionChanged()`  in `CommandView` to be overridden. There, the problem is tackled directly, countering the problem. So, whenever there is a such unwanted *jump* it corrects the position. In addition, the `<%>`-points are selected accordingly.  