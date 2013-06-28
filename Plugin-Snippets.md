This page is intends to show you some examples how to handle different usecases.

## Hooking into an existing function to provide a new functionallity

To provide new functionally, you can also extend existing functions by hooking into their method and overwritting it.

- Example for overwritting rightbar menu entries: 

```javascript
init: function () {
    $('#sb-right a[onclick="codiad.update.check();"]').attr("onclick", "codiad.autoupdate.check();");
}
```

- Example for overwritting filemanager contextmenu entries

```
init: function() {
    $('#context-menu a[onclick="codiad.filemanager.uploadToNode($(\\'#context-menu\\').attr(\\'data-path\\'));"]').attr("onclick", "codiad.demo.denied();");
}
```

Advanced example for overwritting dialogs:

```javascript
init: function() {
    $('#modal-content').hover(function() {
        $('#modal-content a[onclick*=\\'codiad.plugin_manager.install\\']').each(function() {
            $(this).attr("onclick", "codiad.demo.denied();");
        });
        $('#modal-content input[name="project_path"]').attr("readonly", true);
    },function() {});
}
```

More examples could be found at https://github.com/daeks/CodiadDemo/blob/master/demo/instance.instance.js