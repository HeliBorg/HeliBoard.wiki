# What is this?

Heliboard is trying to collect data from volunteers, to help us make gesture typing better! The data collection period ends November 30th 2026, but getting data in before that is really helpful. 

You can find a video containing some more details on [PeerTube](https://makertube.net/w/cQECfDkuLGR9eUQquUEo4K) or [YouTube](https://youtu.be/CyjumVTWtJA)

# Install Heliboard

Installing the FDroid version of Heliboard, using the FDroid client, is suggested unless you know what you are doing; Installing manually will not provide you with updates.

- [How to install F-Droid](https://f-droid.org/en/docs/Get_F-Droid/)
- [Heliboard on F-Droid](https://f-droid.org/en/packages/helium314.keyboard/)
- [Heliboard on Github](https://github.com/Helium314/HeliBoard/releases)

After you have finished installing Heliboard, it is highly recommended you poke around in the settings and customise it to your liking!

# Getting an appropriate library for gesture typing in Heliboard

Some devices come with an appropriate proprietary library preinstalled, which will let Heliboard do gesture typing out of the box. If that isn't the case on your device, you will need to download a library manually. You can know immediately if gesture typing is working by seeing if the "Gesture typing" and "Gesture data gathering" options exist in the settings screen.

Here is an example _without_ gesture typing available.

<img width="540" height="1170" alt="1" src="https://github.com/user-attachments/assets/4c4bf4e8-5786-4178-9f3f-fa4b3d5ad4dc" />

Here is an example _with_ gesture typing available.

<img width="540" height="1170" alt="2" src="https://github.com/user-attachments/assets/fb2faba2-0740-4679-86f1-1b378f9054e3" />

You will need to know the architecture of your CPU, which Heliboard will tell you when you try to load a library file.

Go to Heliboard settings ➜ Advanced ➜ Load gesture typing library.

<img width="540" height="1170" alt="3" src="https://github.com/user-attachments/assets/9e0a3ac3-9930-49a7-911a-210773e2745f" />

<img width="540" height="1170" alt="4" src="https://github.com/user-attachments/assets/7d3cdab8-a3cc-4e9e-bf00-e130e5a836b2" />

The device in the picture would correspond to ARM64.

<img width="540" height="1170" alt="5" src="https://github.com/user-attachments/assets/e4c2ca58-b32b-4116-8832-4d2857bc9e33" />

Once you know which library to download, find it in the options below.

- [ARM64](https://gitlab.com/MindTheGapps/vendor_gapps/-/blob/fe250848941171fe339ca9a44bc9a42aefb0be7d/arm64/proprietary/product/lib64/libjni_latinimegoogle.so)
- [ARM](https://gitlab.com/MindTheGapps/vendor_gapps/-/blob/fe250848941171fe339ca9a44bc9a42aefb0be7d/arm/proprietary/product/lib/libjni_latinimegoogle.so)
- [X86_64](https://gitlab.com/MindTheGapps/vendor_gapps/-/blob/fe250848941171fe339ca9a44bc9a42aefb0be7d/x86_64/proprietary/product/lib64/libjni_latinimegoogle.so)

Then, through the same dialogue we used to find the architecture of your device, you can tap "load library" and find the appropriate file you downloaded

<img width="540" height="1170" alt="6" src="https://github.com/user-attachments/assets/2fa6711f-ead1-493f-ab6c-a512dab41679" />

# How to generate gesture data

After loading the library, you should now be able to access gesture data gathering.

Go to Heliboard settings ➜ gesture data gathering

<img width="540" height="1170" alt="7" src="https://github.com/user-attachments/assets/1cabcab3-7484-424f-aa8d-d457d4a44c0a" />

Tap "start active gathering", and just gesture the words you see on screen! 

<img width="540" height="1170" alt="8" src="https://github.com/user-attachments/assets/cffd2209-0c6d-4880-ae00-e200ee7856ff" />

In this example we want you to gesture "crunch".

<img width="540" height="1170" alt="9" src="https://github.com/user-attachments/assets/eb4abb4a-1421-4554-8ece-f9fdab4e724b" />

As a note, you will need to make sure that Heliboard is the keyboard you are currently using, otherwise we won't be able to record the gestures you make. You will know when a gesture was recognised, because the word will change!

You don't need to do all your gesture making at once. Leaving the gesture data gathering screen won't cause any data to be lost.

If for some reason you don't want to gesture a specific word you can skip it, using the "skip word" button. One reason you might skip a word is you find it far too long for you to comfortably gesture, meaning it might be genuinely unpleasant to do so to the point you would never do it in real life.

<img width="540" height="1170" alt="10" src="https://github.com/user-attachments/assets/d9c5c4d4-7cb4-4659-8f07-1dcf47819c82" />

If you gestured a word, in a way you are very certain was correct, but Heliboard didn't accept it - that could mean the proprietary gesture library did a particularly bad job at recognising the gesture you drew. If you are certain you gestured a word correctly, you can force Heliboard to accept it by pressing the button that pops up in the bottom right. We ask you to please not abuse this feature though. It does make our job harder.

<img width="540" height="1170" alt="11" src="https://github.com/user-attachments/assets/7cf2a9b9-24aa-4a39-8adf-021763976502" />

You don't need to be perfect with the gestures you create. We want to make the user experience better, we aren't trying to bend you to the existing user experience. Though, inevitably, as you gesture more words you will get better at doing what the existing experience wants you to do. 

# How to submit gesture data

Inside the gesture data gathering screen, there is a share button in the bottom right. It is possible for the buttons that pop up during active gathering to cover the share button, but if you go back out of active gathering, you should see it again.

<img width="540" height="1170" alt="12" src="https://github.com/user-attachments/assets/f193fa9c-3e35-4605-b7af-cfc488d52a9c" />

If you tap that button, you will be asked whether you would like to share all the gestures you have made, or just the ones you haven't exported before. If you are feeling very unsure about what to do, you can share all gestures. The only times these will be different is if you exported some data already but chose not to delete it for whatever reason. For instance, you may have wanted to inspect some data yourself before sending it to us.

<img width="540" height="1170" alt="13" src="https://github.com/user-attachments/assets/53520c54-f018-436e-a01e-08f3739c590f" />

From here, just pick an email app on your device to send the email from. Heliboard will make an email for you, addressed to us with your data attached. Double check the zip file is attached and hit send!

If something goes wrong: you can export the gesture data to your device, make a new email to us, and attach the zip file containing the gestures manually.

<img width="540" height="1170" alt="15" src="https://github.com/user-attachments/assets/758ea2b7-91e0-403b-881a-3018636ce4ee" />

# Possible pitfalls when submitting data

Things you might want to know if you customise your keyboard a lot and want to contribute data. Especially if you want to submit data that isn't in English. These things are likely not to be a problem if you don't customise much though!

## Dictionaries

The only dictionaries we are collecting data from are either shipped by default in Heliboard or found in [testing dictionaries repository](https://codeberg.org/Helium314/aosp-dictionaries). If we can't find the word the gesture resolved to, to reproduce the gesture, we can't really use it effectively! To make things simpler for us, we will only collect data from the dictionaries in Heliboard or from the aforementioned repository.

## Duplicate Keys

Keyboards that have the same key in multiple locations, on the base layer, will not function the way you expect when gesture typing. Only one of the keys will be considered a valid key to gesture type with. This is a limitation of gesture typing generally, that we don't know a way around. Sorry! It also may be quite confusing for us when we try to look through the data in the future. We recommend you don't do this!

## Diatrics and Ligatures

The gesturing library we had you download hard codes where letters with diatrics are expected to be. If you move them around, it won't do anything... because they will be ignored in favour of how the library hard codes it. Technically it won't exactly break anything. It will just mean we need to edit the data you send us later.

For instance é should be on the long press of e, and ß should be on the long press of s.

# Background data gathering (starting with v4.0)

Background data gathering may collect all data you enter using gesture typing. This is convenient to use as you can contribute data without the need to do anything other than submit it, but is very sensitive as it may record data you want to keep private.
Background data gathering was developed with a strong focus on privacy, and gives a lot of control to the user.

What you can control about background gathering:
* whenever background collection is active, you will see an indicator on bottom right of the keyboard. The indicator is empty when nothing is recorded, and filled when gesture data will be saved on text field switch or closing the keyboard
  * in this state you can clear the recorded data by pressing the _background gathering_ toolbar key
* you can enable _discard by default_ mode, where data is discarded _unless_ you use the _background gathering_ toolbar key. In this mode, the toolbar key functionality switches from _discard_ to _save_
* long-pressing the toolbar key disables background gathering for five minutes and clears recorded data
* you can exclude specific words from being collected
* you can exclude apps from background gathering (default is blocking _all_ apps, so freshly installed apps are blocked by default)

Additionally:
* the order of submitted data is randomized, so no one can derive the sentences you typed
* background collection is disabled in incognito mode and in sensitive input fields (passwords, email, or whenever the input field requests the keyboard to not learn the words)
* you can review data and decide what exactly you want to discard or submit
* only words from built-in dictionaries or those available at https://codeberg.org/Helium314/aosp-dictionaries are used, everything else will not be saved

We want to clarify that background data gathering is of less value than active data gathering, because we cannot be certain of the word you actually wanted to swipe, even with some detection of corrections in place.
To provide best possibly data quality, you can select suggestions instead of swiping again or correcting the word by tap typing. This way we can be sure about which word you intendet to type.