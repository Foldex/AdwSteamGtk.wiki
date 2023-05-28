This page is intended for help debug issues and explain some common errors you may encounter.

## Running in CLI

To gain further output, run AdwSteamGtk in a terminal with:

`flatpak run io.github.Foldex.AdwSteamGtk`

Output is prefixed and color coded:

- → Normal output
- ✦ Notification/Warning, but continues running
- ✖ Error, execution failed

## Enable Skin (Non-Beta)

After Installing, make sure to select the `Adwaita` skin in Steam's Settings under the `Interface` section.

## Library Theming

As of the [March 15 2023 Update](https://store.steampowered.com/oldnews/191068) the old method of theming the library no longer works.

The installer now has to patch the steam client's files directly in order to theme the library.

This means that a steam client update may reset those files, so try reinstalling if an update makes the library appear unthemed.

## Custom CSS

Make sure to read: [Custom CSS](https://github.com/Foldex/AdwSteamGtk/wiki/Custom-CSS)

As the feature can cause breakages, try disabling it while troubleshooting any issues.

### Non-Beta Steam

Custom CSS has limited use in the Stable Steam Client, it is more useful for use with the Beta Client. See: [Here](https://github.com/Foldex/AdwSteamGtk/wiki/Custom-CSS#non-beta-client)

If you don't mind a more manual process outside of the app and still want full control over theming the Stable Steam Client, you can follow: [This](https://github.com/Foldex/AdwSteamGtk/issues/22#issuecomment-1522595967)

## Uninstall

### Non-Beta

Since the installer patches steam client files directly, simply changing the steam skin will not undo all changes. 

Reinstall with Web theme `None` to unpatch these files.

![image](https://user-images.githubusercontent.com/47908676/235270078-041f7fdb-dc12-402e-ae87-79e07ccbadc7.png)

### Beta

Beta Client Users can simply make use of the menu option.

![image](https://github.com/Foldex/AdwSteamGtk/assets/47908676/14590c73-42dd-4e44-93fe-4704a580903f)


## Common Errors

### Install

#### Failed to Find Valid Symlink

The installer looks for a symlink to resolve the steam data directory to install into, this means it was not found.

- For Native Steam this is: `~/.steam/steam`

- For Flatpak Steam this is: `~/.var/app/com.valvesoftware.Steam/.steam/steam`

By default both are tested, so seeing this message means that both of these paths were not valid.

Typically they should be pointing to:

- Native: `~/.local/share/Steam`

- Flatpak: `~/.var/app/com.valvesoftware.Steam/.local/share/Steam`

Ensure they exist and point to the correct location.

#### Found no Valid Install Targets

This means both flatpak and native steam data dirs could not be found, so the theme was not installed.

See [Failed to Find Valid Symlink](#failed-to-find-valid-symlink)

#### Installer Process Failed

This means the installer has exited with some error. Check the [Output](#running-in-cli) for more info.

***

### Extract

These errors are related to extracting the latest release zip file. The ZIP is stored here:

`~/.var/app/io.github.Foldex.AdwSteamGtk/cache/AdwSteamInstaller/latest.zip`

Usually these errors can be resolved by deleting this file and relaunching.

#### Bad ZIP File

The ZIP file is corrupted, or possibly an incomplete download. See Above.

#### Failed to read ZIP archive

Some IO Error has occurred, preventing the ZIP from being read.

***

### Get Themes

These errors are related to parsing the latest release ZIP file to get available colorthemes.

They are typically the same as [Extract](#extract)

***

### API

These errors are related to the initial query to github's API to check for the latest release.

Typically these are an issue on github's end and can be resolved by retrying.

#### Error Parsing JSON

The API returned non-valid JSON.

#### JSON is missing required keys

The API returned valid JSON but it is missing the version and download urls we need.

***

### Release

These errors are related to downloading the actual release zip returned from github's API.

Typically these are an issue on github's end and can be resolved by retrying.
