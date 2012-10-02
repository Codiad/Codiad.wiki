## Summary:

Any files opened with the editor are loaded into the `active` object. This area allows for accesing all open files.

## Methods:

**init**

    active.init()

Loads the event listeners for the `active` object

**check_draft**

    active.check_draft({path})

Checks if a draft of the file is stored in local storage

**remove_draft**

    active.remove_draft({path})

Removes draft object from local storage

**get_id**

    active.get_id()

Returns the editor ID of the active editor

**get_path**

    active.get_path()

Returns the path of the active editor

**check**

    active.check({path})

Calls the controller to verify if the active file is currently opened by another user

**add**

    active.add({path})

Adds the editor instance to the list of active files

**focus**

    active.focus({path})

Focuses the editor based on the path supplied

**mark_changed**

    active.mark_changed()

Listener called by the `editor` instance which watches for changes to the file content in the editor

**save**

    active.save()

Saves the contents of the currently active file

**remove**

    active.remove({path})

Removes the file from the active list based on provided path

**close**

    active.close({path})

Supporting method for `remove()` method

**rename**

    active.rename({old_path},{new_path})

Renames and changes data attributes when a file or folder/path is renamed

**resize**

    active.resize()

Applies the `resize` method to all active editors (window resize, initial load)

**open_in_browser**

    active.open_in_browser()

Opens the active file in a new browser window

**get_selected_text**

    active.get_selected_text()

Returns highlighted text in active editor

**insert_text**

    active.insert_text({string})

Inserts (or replaces) provided string in current editor

**goto_line**

    active.goto_line({line})

Jumps to specified line in current editor

**move**

    active.move({direction})

Handles CTRL+Up / CTRL+Down active file repositioning key combos

