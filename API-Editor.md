## Summary:

Manages the instantiation and events for the editor objects (Ace Editor)

## Methods:

**open**

    editor.open({path},{content})

Initial call to open a new instance of the editor

**get_id**

    editor.get_id({path})

Returns the editor ID based on the provided path

**select_mode**

    editor.select_mode({file_extension})

Returns the syntax mode of the editor based on the file extension provided

**set_mode**

    editor.set_mode({mode},{instance})

Sets the syntax mode of the editor

**set_theme**

    editor.set_theme({theme},{instance})

Sets the theme of the editor

**set_content**

    editor.set_content({content},{instance})

Sets the content of the editor

**set_font_size**

    editor.set_font_size({size},{instance})

Sets the font size (Int) in pixels for the instance

**set_highlight_line**

    editor.set_highlight_line({True/False},{instance})

Sets wether or not current line should be highlighted

**set_print_margin**

    editor.set_print_margin({True/False},{instance})

Sets wether or not print margin should be shown

**set_indent_guides**

    editor.set_indent_guides({True/False},{instance})

Sets wether or not indent guides should be shown

**set_code_folding**

    editor.set_code_folder({folding_style},{instance})

Sets the display style of code folding (See Ace Documentation)

**set_wrap_mode**

    editor.set_wrap_mode({True/False},{instance})

Sets whether or not lines will wrap (true) or scroll (false) 

**get_content**

    editor.get_content({id})

Returns the content of the editor based on supplied ID

**resize**

    editor.resize({id})

Runs Ace Editor's resize function against the editor

**change_listener**

    editor.change_listener({instance})

Activates the event listener tied to `active.mark_change()`

**get_selected_text**

    editor.get_selected_text({id})

Returns highlighted text of editor with ID provided

**insert_text**

    editor.insert_text({id},{string})

Inserts string into editor with ID provided

**goto_line**

    editor.goto_line({id},{line})

Jumps to specified line in editor with ID provided

**focus**

    editor.focus({id});

Focuses the editor based on ID

**cursor_tracking**

    editor.cursor_tracking({id})

Initializes cursor tracking for editor with supplied ID

**bind_keys**

    editor.bind_keys({instance})

Binds key combos to editor instance

**open_search**

    editor.open_search({type})

Opens `find` or `replace` type search dialog on active editor

**search**

    editor.search({action})

Performs `find`, `replace`, or `replace_all` actions on active editor