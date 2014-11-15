Welcome to the Random-Photo-Screensaver wiki!
=============================================

Features & Benefits RPS 4 Beta
--------
- Media
    - [x] Photo formats
    - [x] Animated gifs
    - [x] Videos
    - [x] Stretch panoramas
    - [x] RAW files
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
    - [x] Fit images to screen
    - [x] Don't scale up small images
- Slideshow
    - Ordering
        - [x] Sequential
        - [x] Random
            - [x] View sequential previous photo in folder (up/down keys)
    - [x] Navigate through previous photos (left/right keys)
    - [x] Use shift, ctrl + alt to skip multiple images
    - [x] Additional & selectable transition animations/effects
- Keyboard shortcuts
    - [x] Exit on mouse movement
    - [x] Select monitor (1...9 / 0: all)
    - [x] Delete current file(s) (to recycling bin)
    - [x] Open current file(s) in explorer
    - [x] Open current file(s) in custom editor [ctrl + e]
    - [x] Automatically rotate images according to exif data
    - [x] Rotate (Exif save)
- Wallpapers
    - [x] Set wallpaper (never, daily, every run)
    - [x] Set wallpaper from shortcut (W key)
- Configuration
    - [x] Allow css local settings/layout override 
    - [ ] Use GUI to alter fonts/positions/colours/etc of elements (clock, filename, ...)
- Miscellaneous
    - [ ] Load website
    - [ ] Kiosk mode (require password/pin for all options but browsing)
    - [x] Record last x photos shown / Resume with last picture, have last # history available?
    - [x] Update checker / (automatic) installer (excludes exiftool/ufraw)

Suggest a new feature by [opening an issue](https://github.com/marijnkampf/Random-Photo-Screensaver/issues/new) or [online form on abScreensavers.com](http://www.abscreensavers.com/contact)

Bugs
====
- [ ] Bug: Config won't be processed in 1 out of 5 Preview button clicks
- [ ] Run only one rps4.exe process
- [ ] Apply button for folder changes / apply changes when config screen closed
- [x] Cache config settings in C# as playing videos causes DOM to be slow/not available
- [ ] Save hidden attributes
- [ ] Re-read database content (after changing hidden folder/file settings)
- [ ] Shortcut keys using ctrl/shift/alt when exit on keyboard is switched on
- [ ] Allow mouse movements for 1.5 seconds after closing config
- [ ] Having to press Esc twice after showing and hiding config screen
- [ ] Fix config search / highlight
- [ ] Keypress on preview breaks
- [ ] Hide/show mouse cursor Config screen
- [x] Limit history ##,### entries to avoid potential out of memory crash
- [x] Store settings from Screen saver Config (add Save button?)
- [x] Fix single quotes in file/folder names
- [x] Stretch small images
- [x] Bugfix: avi movies stay stuck on screen
- [x] Don't show images outside folder select (purge from DB?)
- [x] Set correct screensaver bounds in preview
- [x] Config: Disable show selected folders when in manual edit mode.
