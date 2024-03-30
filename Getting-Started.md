**Note:** This guide assumes that you've already installed Hachimi. To learn how to install Hachimi, check out the [Installation](https://github.com/Hachimi-Hachimi/Hachimi?tab=readme-ov-file#installation) section on the project's README.

Also, most of this should be self-explanatory, but this is here for referencing just in case.

# First Time Setup
Upon launching the game for the first time after installing Hachimi, you should be greeted by this dialog:

<img src="https://github.com/Hachimi-Hachimi/Hachimi/assets/25358041/af339bc7-8b1f-438f-b9bf-aee6d5ed2e6d" height="300">

*If you don't see it, it means that Hachimi has not been installed correctly. Please check the install guide and try again.*

Tap on Next and choose your preferred translation repo, then tap on Done to save your configuration and start the update check.

Hachimi will now prompt you to download a new translation update, click on Yes to start downloading the translation files.

## FAQs
- The update just finished installing but everything's still not translated. Why?

The translations may have been installed, but the game hasn't attempted to load the new translations yet. Simply navigate to another screen (that triggers a loading procedure) and you should see translations appearing.

- Can I play the game while the update is in progress?

Yes, it is totally fine to continue playing the game while the translation data is still being updated, but do note that translations are disabled during update and will disappear when you navigate away from the current screen in the game. It should come back once it finishes installing and the game starts loading it (see above).

- I accidentally closed the game while it was installing. Is it over for me?

Nope. Just open the game back up again and it should ask you to start downloading from the beginning.

- What's that `.tl_repo_cache` file in my Hachimi folder? Can I eat it?

No. It's used to track the current state of the translation files for incremental updates later on; do not modify it manually or delete it.