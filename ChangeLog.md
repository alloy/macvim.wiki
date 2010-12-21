This page lists changes by snapshot in reverse chronological order since the
release of MacVim 7.3.  The list itself is not meant to be exhaustive, check
the commit history to see every change.

The latest snapshot can be downloaded from the
[downloads page](http://github.com/b4winckler/macvim/downloads).  Snapshots are
only available for Mac OS X 10.6+ and do not support automatic updating.

### Snapshot 56

*   Avoid clearing the command line when resizing a Vim window (fixes problems
    with Command-T plugin)
*   Proxy icon is only disabled when _current_ buffer is modified
*   Fix crash caused by external commands generating non-UTF8 text (Kazuki
    Sakamoto)
*   Listen to input source change notifications so CursorIM highlight gets
    updated properly (Kazuki Sakamoto)
*   Fix problems with window constraining/cascading when using multiple screens
*   Entering full screen on startup now uses correct screen
*   Update to Vim 7.3.087

### Snapshot 55

*   Change heuristic for setting the working directory when opening files from
    Finder: the pwd is never changed for a visible window; a window that
    is shown as the result of opening files has the pwd set to the directory
    of the first file opened.
*   Fix marked text regression (introduced in snapshot 54).

### Snapshot 54

*   Fix bug which caused DTerm not to work when MacVim was in full screen mode
    (Dmitry Vazhov)
*   Fix bug where a window would freeze when opening files e.g. via PeepOpen
*   Add support for trackpad swipe gesture.  Use swipe left/right to go
    back/forward in help files.  See `:h gestures`.
*   Don't display an error when opening a file from Spotlight (this would
    happen if the file did not contain the search query).
*   Fix bug which would cause a window to freeze when using the zsh shell
    (Nikola Knežević)
*   Update to Vim 7.3.019
