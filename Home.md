Welcome to the Random-Photo-Screensaver wiki!
=============================================

Features & Benefits RPS 4 Beta
--------
- Media
    - [x] Photo formats
    - [x] Animated gifs
    - [x] Videos
         - [ ] Improve video controls (play whole video, play xx seconds of video, random start position)
    - [x] Stretch panoramas
    - [x] RAW files
    - [ ] Cache networked files

- Image database (instant access to all file once indexed)
    - [ ] Filters on filename / metadata
    - [x] Hide system attribute hidden files
    - [x] Better/easier selection of folders to include / exclude
    - [x] Exclude all subfolders
- Multi monitor support
    - [x] Synchorised / non-synchronised changing of images
- Show
    - [x] Clock (none, current time, running time)
    - [x] Filenames
    - [x] Fit images to screen (in contain and cover modes)
    - [x] Zoom images to cover full screen
        - [ ] Cut off point for portrait pictures (as in Google Chromecast)
    - [x] Don't scale up small images
    - [x] Same image on each monitor
- Slideshow
    - Ordering
        - [x] Sequential
        - [x] Random
            - [x] View sequential previous photo in folder (up/down keys)
    - [x] Navigate through previous photos (left/right keys)
    - [x] Use shift, ctrl + alt to skip multiple images
    - [x] Additional & selectable transition animations/effects
        - [ ] Pan and zoom (Ken Burns effect)
- Keyboard shortcuts
    - [x] Exit on mouse movement
    - [x] Select monitor (1...9 / 0: all)
    - [x] Delete current file(s) (to recycling bin)
    - [x] Open current file(s) in explorer
    - [x] Open current file(s) in custom editor [ctrl + e]
    - [x] Automatically rotate images according to exif data
    - [x] Rotate (Exif save)
    - [ ] Blacklist image (added metadata?)
- Wallpapers
    - [x] Set wallpaper (never, daily, every run)
    - [x] Set wallpaper from shortcut (W key)
- Configuration
    - [x] Allow css local settings/layout override 
    - [ ] Use GUI to alter fonts/positions/colours/etc of elements (clock, filename, ...)
    - [ ] Ignore database (manually reading/updating)
- Command Line
    - [ ] Update command line in FAQ/help
    - [x] /a [path] 
          Sets [path] as current screensaver, example:
          /a "C:\Program Files\abscreensavers.com\Random Photo Screensaver\RPS4.exe"
    - [x] /c
          Open RPS configuration screen
    - [x] /t hwnd [hwnd]
          /p hwnd [hwnd]
          Preview screensaver
          /p 8456 23247
    - [x] /on
          Enable screensaver in registry
    - [x] /off
          Disable screensaver in registry
    - [x] /w
          Set random wallpaper
    - [ ] /f [path]
          Run random screensaver on specified path (including database/caching settings)
- Miscellaneous
    - [ ] Load website
    - [ ] Kiosk mode (require password/pin for all options but browsing)
    - [ ] Change wallpaper every x minutes (keep RPS in memory)
    - [x] Record last x photos shown / Resume with last picture, have last # history available?
    - [x] Update checker / (automatic) installer (excludes exiftool/ufraw)
    - [x] File log for debugging images caused a crash (log stored before image is shown)

Suggest a new feature by [opening an issue](https://github.com/marijnkampf/Random-Photo-Screensaver/issues/new) or [online form on abScreensavers.com](http://www.abscreensavers.com/contact)

Bugs
====
- Installer
  - [x] Set screensaver for current user (rather than admin)
  - [ ] install doesn't create or update shortcuts, even if the option is unselected to not install shortcuts.
  - [ ] Uninstaller doesn't remove sqlite files for non admin user.
  - [ ] Add ignore this update option

- Random Photo Screensaver
- [x] Filter not always coming on
- [ ] Images not updating on Windows XP dual setup
- [ ] Network drives/folders in folder treeview
- [ ] If no folder selected (in copy and paste view) treeview computer (all drives checked), but no folders are included
- [ ] Allow mouse movements for 1.5 seconds after closing config
- [ ] Add highlight back to config search
- [ ] Rotate image not updated after previous/next navigation when filters are enabled.
- [ ] If exclude subfolders is checked and a folder with subfolders is selected it checks all of the subfolders in green rather than greyed out.
- [x] If exclude subfolders is checked and a folder with subfolders is selected it checks all of the subfolders.
- [x] Apply button for folder changes / apply changes when config screen closed
- [x] Save hidden attributes
- [x] Remove No images found in folder(s)... once images are found
- [x] Still in the initial opening of Settings, I couldn't deselect/select the random timing option.  I set min and max to 30s, but the checkbox wouldn't go away.  When I closed settings, then opened again from Screensaver Options, the check was unselected.
- [x] In the initial opening of Settings, I turned off the clock on both screens, but when running the preview (and subsequently opening the settings again) the clock was displayed on Monitor #2.
- [x] The bug is back where 2 panoramic images show up (1 on each screen) when starting the screensaver, but then works normally in panorama mode for all subsequent images.
- [x] Fix not loading of config.html
- [x] Re-read database content (after changing hidden folder/file settings)
- [x] Bug: Config won't be processed in 1 out of 5 Preview button clicks
- [x] Run only one rps4.exe process
- [x] Cache config settings in C# as playing videos causes DOM to be slow/not available
- [x] Shortcut keys using ctrl/shift/alt when exit on keyboard is switched on
- [x] Having to press Esc twice after showing and hiding config screen
- [x] Hide/show mouse cursor Config screen
- [x] Limit history ##,### entries to avoid potential out of memory crash
- [x] Store settings from Screen saver Config (add Save button?)
- [x] Fix single quotes in file/folder names
- [x] Stretch small images
- [x] Bugfix: avi movies stay stuck on screen
- [x] Don't show images outside folder select (purge from DB?)
- [x] Set correct screensaver bounds in preview
- [x] Config: Disable show selected folders when in manual edit mode.
