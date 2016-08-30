###1. Compass Button (Generic)

   **About**<br>
   The idea behind this feature is to improve the user experience while playing. Instead of relying only on the pure text communication wit the game through the interpreter, some buttons with the most often used commands are being added. Here, in the generic Compass Button, the four compass direction are implemented to ease up the in-game player movement. The button consists of for arrows and is place in the right bottom corner, right above the keyboard. When pressed, it acts as if the user has typed by hand the respective direction command. Resulting in a game movement in the given direction.

   **Frontend**<br>
The frontend uses some drawables, in the form of arrows to signal the four directions. The background of which is transparent. The are being overlain the main text view, in the bottom right corner. This particular setting was mainly useful for players who tend to use their thumbs when using the device.

   **Backend**<br>
The compass consisting buttons are added to the View of the Interpreter activity. In the respective `OnClicklistener` a binary semaphore is being used to keep the execution block atomic, i.e. the actions of setting the flag and sending a `KEYCODE_ENTER` to print the *input* are executed as an unified and consistent action. In the class Glk all the set and released flags are being controlled. TextBufferWindow's TextWatcher in the CommandView is responsible for the reading of the input. There given the flag is set, the direction is passed onto the the `lineInputAccepted()` method to create a LineInputEvent. The hack used here is, that due to the sent enter signal the text (`""`) is overwritten with the set flag value. Now, because of the semaphore we are always on the safe side, because the whole sequence of operations is turned into one single atomic action. At the end the flag is freed.

There was an intended Drag'nDrop Compass, but since the feature was thrown away, any further optimizations are stalled.

###2. File Path
   **About**<br>
The goal of this feature was to enable the users to manually pick the folder from which the IF games are loaded. So far it was only possible to load games from the default folder, which could cause problems if the user was using several different IF interpreters or wanted to load games from an external memory card.
Now the user can change the file path from which the IFs are loaded in the settings or restore the default file path and load from the preset folder.

   **Frontend**<br> 
The user can change or restore the file path in the settings. The search for IFs is recursively, so when choosing another folder to load from, all games in this folder and each sub-folder will be displayed in the main menu. Thus, if the root folder is selected, all games on the device will be displayed.

   **Backend**<br>
 

###3. Android Studio Porting
   **About**<br>
As we started working on this project we decided to work with Android Studio because of the native Android Support, the Gradle Integration and the clear layout.
As the latest prior version of 'Son of Hunky Punk' was not compatible with Android Studio. We could solve this by compiling the libraries - that were not recognized by Android Studio - with the Android NDK. Afterwards the libraries could simply be imported and the whole project was ported to Android Studio.
 

###4. Swipe
   **About**<br>
This feature allows the users to scroll through all available IF games very easily in the game details. In the previous version this was not possible - the user could open a game in the main menu but it was impossible to move to another game from the game details. To pick another game the user had to go back to the main menu.


   **Frontend**<br> 
To scroll through all the games simply use your finger to slide the screen from left to right or the other way round. This also works in landscape mode.

   **Backend**<br>
The class GamesList is responsible for listing all IF games is saving the `position` and the `ID` of each game. `position` is the index of each game in the displayed list, meaning at which position the game will be displayed. `ID` is the index from the local database of the IFs.
The mapping from `ID` to `position` is done with an Array which is created when the GamesList view is created.

Whenever the user switches to the game details, the `position` is looked up in the array. Thus, we can conclude which game has to be loaded and displayed next when the slide gesture is executed.
The detection of the swipe gesture is done by the SwipeDetector.

 
###5. Day & Night Mode
   **About**<br>
A user requested feature. Its purpose is to soothe the player's eyes when playing in the dark presenting a user-friendly game environment. It reverts the colours depending on the user's preferences. 

   **Frontend**<br> 
An On/Off-Switch Preference is used for the function layout. The name of the preference is simply "Night Mode" and it can be found in the preferences menu. Its default value is `false` or just *off*. When toggled a toast message appears. In the PreferenceActivity class the toggled mode values are set. These represent the background colour, the text colour and the input style. For a night background is chosen dark grey (`Color.DKGRAY`). In the Night Mode the text colour, black by default, is reverted to white. The input style remains bold but with a changed colour - red. The default input style's colour is dark green.

   **Backend**<br>
The reverting of the colours comes off as setting the respective constants in the TextBufferWindow class and then applying those with their methods in the View-constructors of the Command-, Prompt- and _View-views. When, additionally set in the `onPreDraw` method the colours are being refreshed right away. (For Issue #9 fix, please, see [this](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/9)). Especially, useful for phones, where there is a built-in Preference Menu as a Button (e.g. Samsung Galaxy S4). Since SharedPreferences are used, the lastly set switch value is easily restored. Since the input style is normally created as a resource, it is only compiled and not dynamically available to change. Because of that another style - `STYLE_NIGHT`, is created and swapped on the spot. Lastly, the set preference mode is persistent and remembers its last state.

###6. TypeToCopy and Shortcut Commands

   **About**<br>
This provides the user with fast and convenient type-in method. Instead of going only with the cumbersome Android keyboard, the user can easily copy whole words with a single click and use one-click buttons, called shortcut-buttons, to submit the appropriate command. 

   **Frontend**<br> 
The copy, as well as the shortcuts, are switchable in the Preferences-menu. Apart from that there is the whole submenu `Manage Shortcuts` from where the user could easily define new ones and change their order in a drag and drop manner. The auto enter CheckBox cares for the automatic submit of the command. When a word is copied, the special characters, `<%>`, called placeholders or insertion points, are filled. If there are no such ones, the word is appended to the input that is already on the command line with a separating space. There is a help button in the top right corner of the `Manage Shortcuts` submenu. The shortcuts are realized through a HorizontalScrollView to enable, basically, an unlimited number of buttons. The buttons itself are the so called `CardView`s. 

   **Backend**<br>
Copy is executed on a `ACTION_UP` event. On `ACTION_DOWN` the down-time is measured to see if the click was long. It also differentiates between a single long click and a scroll or a moving long click. It is realized in the `MovementMethod` subclass. Two helper method are being used. First, the `getOffset()` transforms a click's position to an offset of the TextView's text. Then the `stringHelper()` makes from a single offset position a whole selection of a word. Then the IPs are filled accordingly. In the process 2 bugs were found - [this](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/41) and [that](https://github.com/BeniEnge/as_son_of_hunkypunk/issues/51).

Shortcuts use two command methods: with and without auto enter. They are filled dynamically and internally hide the auto enter flag from the user - `$`. There are error messages that provide the user with useful directions when filling in the commands.