# codiad.editor


Editor Component for Codiad

---------------------------

Manage the lifecycle of Editor instances

---




    ## Methods:


        **getSettings**


            Retrieve editor settings from localStorage


        **addInstance**


            Create a new editor instance attached to given session


        **exterminate**


            Remove all Editor instances


        **removeSession**


            Detach EditSession session from all Editor instances replacing

            them with replacementSession


        **forEach**


            Convenience function to iterate over Editor instances

            Parameters:

            fn - {Function} callback called with each member as an

            argument


        **getActive**


            Get the currently active Editor instance

            In a multi-pane setup this would correspond to the

            editor pane user is currently working on.


        **setActive**


            Set an editor instance as active

            Parameters:

            i - {Editor}


        **setSession**


            Change the EditSession of Editor instance

            Parameters:

            session - {EditSession}

            i - {Editor}


        **selectMode**


            Select file mode by extension

            Parameters:

            e - {String} File extension


        **setMode**


            Set the editor mode

            Parameters:

            m - {TextMode} mode

            i - {Editor} Editor (Defaults to active editor)


        **setTheme**


            Set the editor theme

            Parameters:

            t - {String} theme eg. twilight, cobalt etc.

            i - {Editor} Editor instance (If omitted, Defaults to all editors)

            For a list of themes supported by Ace - refer :

            https://github.com/ajaxorg/ace/tree/master/lib/ace/theme

            TODO: Provide support for custom themes


        **setContent**


            Set contents of the editor

            Parameters:

            c - {String} content

            i - {Editor} (Defaults to active editor)


        **setFontSize**


            Set Font Size

            Set the font for all Editor instances and remember

            the value for Editor instances to be created in

            future

            Parameters:

            s - {Number} font size

            i - {Editor} Editor instance  (If omitted, Defaults to all editors)


        **setHighlightLine**


            Enable/disable Highlighting of active line

            Parameters:

            h - {Boolean}

            i - {Editor} Editor instance ( If left out, setting is

            applied to all editors )


        **setPrintMargin**


            Show/Hide print margin indicator

            Parameters:

            p - {Number} print margin column

            i - {Editor}  (If omitted, Defaults to all editors)


        **setIndentGuides**


            Show/Hide indent guides

            Parameters:

            g - {Boolean}

            i - {Editor}  (If omitted, Defaults to all editors)


        **setCodeFolding**


            Enable/Disable Code Folding

            Parameters:

            f - {Boolean}

            i - {Editor}  (If omitted, Defaults to all editors)


        **setWrapMode**


            Enable/Disable Line Wrapping

            Parameters:

            w - {Boolean}

            i - {Editor}  (If omitted, Defaults to all editors)


        **getContent**


            Get content from editor

            Parameters:

            i - {Editor} (Defaults to active editor)


        **resize**


            Resize the editor - Trigger the editor to readjust its layout

            esp if the container has been resized manually.

            Parameters:

            i - {Editor} (Defaults to active editor)


        **changeListener**


            Mark the instance as changed (in the user interface)

            upon change in the document content.

            Parameters:

            i - {Editor}


        **getSelectedText**


            Get Selected Text

            Parameters:

            i - {Editor} (Defaults to active editor)


        **insertText**


            Insert text

            Parameters:

            val - {String} Text to be inserted

            i - {Editor} (Defaults to active editor)


        **gotoLine**


            Move the cursor to a particular line

            Parameters:

            line - {Number} Line number

            i - {Editor} Editor instance


        **focus**


            Focus an editor

            Parameters:

            i - {Editor} Editor instance (Defaults to current editor)


        **cursorTracking**


            Setup Cursor Tracking

            Parameters:

            i - {Editor} (Defaults to active editor)


        **bindKeys**


            Setup Key bindings

            Parameters:

            i - {Editor}


        **openSearch**


            Present the Search (Find + Replace) dialog box


        **search**


            Perform Search (Find + Replace) operation



