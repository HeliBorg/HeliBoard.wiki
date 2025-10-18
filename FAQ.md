### Add a dictionary
First download the dictionary file, e.g. from [here](https://codeberg.org/Helium314/aosp-dictionaries#dictionaries). Then go to _dictionaries_  settings, and either click on "add dictionary from file", or click on the language and the "add dictionary from file". Next select the file, and adjust the language if necessary. Alternatively you can open a `.dict` file in a file explorer with HeliBoard and then select the language. Note that the latter method does not work with all file explorers.

### Unwanted words are suggested
A simple way is removing the suggestion by long-pressing the suggestion and then tapping the bin icon. This will remove words from personal and history dictionaries, and add them to an internal blacklist in case they are in contacts or main dictionaries.
In case you want to investigate where the words are coming from, you can enable debug settings by first pressing the version number in _About_ several times, and then go to Advanced -> Debug settings. Here you can dump dictionary contents to log output (use a log tool or save the logs in _About_), and you can enable Debug mode. When you long press a suggestion twice when in debug mode, you will get a popup informing you from which dictionary (type and langauge) the suggestion is coming.
You can have up to 4 dictionary types:
* main: this can be an internal dictionary bundled with the app, or use-provided dictionary (see above).
* history: contains words typed by the user, including next-word data. This dictionary is not filled in incognito mode, and will be deleted when disabling _personalised suggestions_. When using multilingual typing, the user history dictionary may occasionally add words to the wrong language.
* personal (user) dictionary: device dictionary where users can add words. You can manage the words in device settings -> System -> Langauges & input -> Personal dictionary, or in HeliBoard -> Text correction -> Personal dictionary.
Optionally you can let HeliBoard automatically add words to the personal dictionary. Words are added when they are not in the main dictionary, and they are in the history dictionary with a certain internal _frequency_ value (i.e. you are repeatedly typing the same word).
* contacts dictionary: this dictionary contains names of your contacts. It's disabled by default.

### Emoji search
You can get addon dictionaries for emoji suggestions in the [dictionaries repo](https://codeberg.org/Helium314/aosp-dictionaries). An actual search function does not exist yet.

Go to the HeliBoard Settings. First to Dictionaries. For the languages that you are using;
* tap them to open their settings
* there should be a link at the bottom to download the emoji dictionary, download and save that locally
* select the file picker for the emoji dictionary and select the file you just downloaded

Then go back to settings, now go to Auto-Suggest. In the bottom section (suggestions), enable the option to suggest emojis.

### Cannot switch / choose layout
This is only possible when _use system languages_ is disabled. You can select the layout when tapping on the language.

### How to customize layout
Go to layout selection and use the `+` button, then you can add a custom layout, either from a file or you can copy and edit an existing layout.

### No suggestions for some language
Check [dictionaries repo](https://codeberg.org/Helium314/aosp-dictionaries) whether a dictionary is available. If there is one, download it and add it in the dictionary settings.

### No suggestions in some app / text field
This app respects the [no suggestions flag](https://developer.android.com/reference/android/text/InputType#TYPE_TEXT_FLAG_NO_SUGGESTIONS) set by some input fields, i.e. the developer does not want you to see suggestions here. Best do in issue report for that app if you think this behavior is wrong. Alternatively you can enable the _always show suggestions_ setting that overrides the _no suggestions_ flag.

### Missing or unwanted autocorrect
You can tune the autocorrect confidence, i.e. how likey autocorrect will kick in, in _Text correction_ settings. With the _More auto-correction_ setting you can enable autocorrect in text fields where autocorrection [might not be wanted](https://github.com/Helium314/HeliBoard/blob/main/app/src/main/java/helium314/keyboard/latin/InputAttributes.java#L115-L121), like mail addresses.

### Multilingual typing (type in multiple languages without switching manually)
Go to _Languages & Layouts_, select the main language, and tap text below _multilingual typing_ to add a language. Note that the selection is limited to languages with the same script as the main language, and to languages that have a dictionary. So if you want e.g. Finnish as secondary language, first go to dictionary settings and add a Finnish dictionary.

### How to enable glide typing
There is no glide typing built into this app, but you can load compatible libraries: Go to Settings -> Advanced... -> _load gesture typing library_ and point to a file (setting not available in _nouserlib_ version). You can extract the file from GApps packages ("_swypelibs_"), or download one [here](https://github.com/erkserkserks/openboard/tree/master/app/src/main/jniLibs). Make sure to use the correct version (app will tell you which one to use during this process).

### Glide typing is not working after loading a library
Possibly the download was corrupted, or you downloaded the wrong file. If you get a "_unknown file_" confirmation popup, it is likely you are not using the correct file (or you might be using a different version of the library). In rare cases, there might be crashes when the file is not in internal storage, or some [Samsung-specific problems](https://stackoverflow.com/a/75286899). 

### German layout with / without umlauts
_German (Germany)_ layout has umlauts in the default state, _German_ layout doesn't. But you can always customize the layouts.

### Enable / disable / change the spell checker (red underlined words)
You can set the spell checker in System (not HeliBoard) Settings -> System -> Languages -> Advanced -> Spell Checker. The exact location may vary, with exact Android version. Here you can set the app doing the spell check, and the language to check. Note that HeliBoard spell checker ignores the selected language, and instead uses whatever keyboard langauges are currently active (including secondary languages when using multilingual typing).

### Spell checker is not checking all languages in multilingual typing
Make sure you actually enabled HeliBoard spell checker (see above).

### Words added to Gboard dictionary are not suggested
Gboard uses its own dictionary instead of the system's personal dictionary. See [here](https://github.com/Helium314/HeliBoard/issues/500#issuecomment-2032292161) for how to export the words.

### What is `<word>` from settings?
* _Layout_: typically refers to the letters / letter arrangement on the keyboard without special keys like shift or space, but there are also [other layouts](https://github.com/Helium314/HeliBoard/wiki/Layouts#what-layouts-exist-in-heliboard)
* _Popup (key)_: additional keys shown on long press
  * _Pop-up on key press_: short preview popups when you press a key
* _Subtype_: Set of language, keyboard layout and some optional settings like multilingual typing
* _Hint_: Symbol on top right of a key indicating one of the popup keys
* _Functional hint_: `...` indicator on bottom right of the key indicating special functionality
* _Style_: general look of the keys, font, and icons
* _Toolbar_: the bar on top of the keyboard that shows some buttons/keys instead of suggestions.
* _Pinned toolbar key_: toolbar key that is also shown on "normal" suggestion strip.
* _Gesture typing_: type by sliding through the letters. Also known as _glide typing_, _swipe typing_, _swyping_, and other words.
* _Floating preview_: preview of the current gesture typing word shown above the finger.
* _Rapid typing cooldown_: time during which gesture typing is blocked after a key tap.

### What is the _nouserlib_ version?
The normal version (_release_) allows the user to provide a library for glide typing, while the _nouserlib_ version does not. Running code that isn't supplied with the app is _dynamic code loading_, which is a security risk. Android Studio warns about this:
  > Dynamically loading code from locations other than the application's library directory or the Android platform's built-in library directories is dangerous, as there is an increased risk that the code could have been tampered with. Applications should use loadLibrary when possible, which provides increased assurance that libraries are loaded from one of these safer locations. Application developers should use the features of their development environment to place application native libraries into the lib directory of their compiled APKs.
  The app checks the SHA256 checksum of the library and warns the user if it doesn't match with known library versions. A mismatch indicates the library was modified, but may also occur if the user intentionally provides a different library than expected (e.g. a self-built variant).
  Note that if the the app is installed as a system app, both versions have access to the system glide typing library (if it is installed).

### App crashing when using as system app
This happens if you do not install the app, but just copy the APK. Then the app's own library is not extracted from the APK, and not accessible to the app. You will need to either install the app over itself, or provide a library.

### Where on disk are the files stored (when having root access)
Starting at Android 7, some files and the main shared preferences file are not in the default location, because the app is using [device protected storage](https://developer.android.com/reference/android/content/Context#createDeviceProtectedStorageContext()). This is necessary so the settings and layout files can be read before the device is unlocked, e.g. at boot. The files are usually located in `/data/user_de/0/<package_id>/`, though the location may depend on the device and Android version.
