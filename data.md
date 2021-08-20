# No database

nightTab is privacy first extension and does not save any user data on a remote database. All data is saved locally in the browser.

Data controls can be found in ![Settings](image/icon/settings.svg) `Menu` > `Data`.

# Restore data

Use ![Settings](image/icon/settings.svg) `Menu` > `Data` > `Restore` > `Import data` to restore a nightTab backup JSON file.

`Bookmarks`, `Theme` or `Settings` of a nightTab setup can be restored from a backup JSON file.

-  Selecting `Bookmarks` will import the user added bookmarks which will keep any custom Colours, Accents and Borders each may have.
-  Selecting `Theme` will import the Colour, Accent, Fonts, Background and any saved Custom Themes.
-  Selecting `Settings` will import the Layout size and position, Header area size, Bookmark area size and other user settings.

After selecting which parts of the backup JSON file to restore click `Import` to complete the process.

![nightTab Demo](image/import-data.gif)

# Backup data

You should frequently backup your settings. This can easily be done from the ![Settings](image/icon/settings.svg) `Menu` > `Data` > `Backup` > `Export Data`.

A backup [JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON#no_really_what_is_json) file will be saved to your device. This backup file will be named with a data and timestamp for easy reference, e.g. `nightTab backup - 2021.08.16 - 09 10 29.json`.

You can use this backup file to restore your settings on any device with nightTab installed.


# Clear data

Use ![Settings](image/icon/settings.svg) `Menu` > `Data` > `Clear` > `Clear all data` to reset nightTab to the default state.

Alternatively, reset nightTab to the default state while keeping all bookmarks and groups. This can be done from ![Settings](image/icon/settings.svg) `Menu` > `Data` > `Clear` > `Clear all except bookmarks`.
