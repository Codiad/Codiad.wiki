## codiad.editor



Editor Component for Codiad

---------------------------

Manage the lifecycle of Editor instances


---




### Methods:


-  **getSettings**


   Retrieve editor settings from localStorage


-  **addInstance**


   Create a new editor instance attached to given session


-  **exterminate**


   Remove all Editor instances


-  **removeSession**


   Detach EditSession session from all Editor instances replacing

   them with replacementSession


-  **forEach**


   Convenience function to iterate over Editor instances

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>fn</td><td>Function</td><td> callback called with each member as an</td></tr>

   </table>

   argument


-  **getActive**


   Get the currently active Editor instance

   In a multi-pane setup this would correspond to the

   editor pane user is currently working on.


-  **setActive**


   Set an editor instance as active

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td></td></tr>

   </table>


-  **setSession**


   Change the EditSession of Editor instance

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>session</td><td>EditSession</td><td></td></tr>

   <tr><td>i</td><td>Editor</td><td></td></tr>

   </table>


-  **selectMode**


   Select file mode by extension

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>e</td><td>String</td><td> File extension</td></tr>

   </table>


-  **setMode**


   Set the editor mode

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>m</td><td>TextMode</td><td> mode</td></tr>

   <tr><td>i</td><td>Editor</td><td> Editor (Defaults to active editor)</td></tr>

   </table>


-  **setTheme**


   Set the editor theme

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>t</td><td>String</td><td> theme eg. twilight, cobalt etc.</td></tr>

   <tr><td>i</td><td>Editor</td><td> Editor instance (If omitted, Defaults to all editors)</td></tr>

   </table>

   For a list of themes supported by Ace - refer :

   **https** : //github.com/ajaxorg/ace/tree/master/lib/ace/theme

   **TODO** :  Provide support for custom themes


-  **setContent**


   Set contents of the editor

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>c</td><td>String</td><td> content</td></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **setFontSize**


   Set Font Size

   Set the font for all Editor instances and remember

   the value for Editor instances to be created in

   future

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>s</td><td>Number</td><td> font size</td></tr>

   <tr><td>i</td><td>Editor</td><td> Editor instance  (If omitted, Defaults to all editors)</td></tr>

   </table>


-  **setHighlightLine**


   Enable/disable Highlighting of active line

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>h</td><td>Boolean</td><td></td></tr>

   <tr><td>i</td><td>Editor</td><td> Editor instance ( If left out, setting is</td></tr>

   </table>

   applied to all editors )


-  **setPrintMargin**


   Show/Hide print margin indicator

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>p</td><td>Number</td><td> print margin column</td></tr>

   <tr><td>i</td><td>Editor</td><td>  (If omitted, Defaults to all editors)</td></tr>

   </table>


-  **setIndentGuides**


   Show/Hide indent guides

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>g</td><td>Boolean</td><td></td></tr>

   <tr><td>i</td><td>Editor</td><td>  (If omitted, Defaults to all editors)</td></tr>

   </table>


-  **setCodeFolding**


   Enable/Disable Code Folding

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>f</td><td>Boolean</td><td></td></tr>

   <tr><td>i</td><td>Editor</td><td>  (If omitted, Defaults to all editors)</td></tr>

   </table>


-  **setWrapMode**


   Enable/Disable Line Wrapping

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>w</td><td>Boolean</td><td></td></tr>

   <tr><td>i</td><td>Editor</td><td>  (If omitted, Defaults to all editors)</td></tr>

   </table>


-  **getContent**


   Get content from editor

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **resize**


   Resize the editor - Trigger the editor to readjust its layout

   esp if the container has been resized manually.

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **changeListener**


   Mark the instance as changed (in the user interface)

   upon change in the document content.

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td></td></tr>

   </table>


-  **getSelectedText**


   Get Selected Text

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **insertText**


   Insert text

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>val</td><td>String</td><td> Text to be inserted</td></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **gotoLine**


   Move the cursor to a particular line

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>line</td><td>Number</td><td> Line number</td></tr>

   <tr><td>i</td><td>Editor</td><td> Editor instance</td></tr>

   </table>


-  **focus**


   Focus an editor

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td> Editor instance (Defaults to current editor)</td></tr>

   </table>


-  **cursorTracking**


   Setup Cursor Tracking

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td> (Defaults to active editor)</td></tr>

   </table>


-  **bindKeys**


   Setup Key bindings

   

   **Parameters:**

   <table>

   <tr><th>Parameter</th><th>Type</th><th>Details</th></tr>

   <tr><td>i</td><td>Editor</td><td></td></tr>

   </table>


-  **openSearch**


   Present the Search (Find + Replace) dialog box


-  **search**


   Perform Search (Find + Replace) operation




