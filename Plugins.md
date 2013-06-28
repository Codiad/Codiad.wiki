## Summary:

Plugins are extensions to Codiad's core functions. Each plugin is stored in the plugins folder and can be enabled/disabled individually. They are stored in the plugins folder and loaded automatically to the system. By default, the plugin is not enabled and has to be enabled by an administrator.

## How to add a new plugin to Codiad

Put the folder of your plugin into the plugins folder. Enable it in the "Plugins" menu

## How to write own plugins

Each plugin needs at least 2 files to have in its directory. There is also a template available at https://github.com/Fluidbyte/Codiad-Plugin-Template


**Meta Data File**

    plugin.json

Plugin file contains information about the plugin, like name or author. It is formatted in JSON:

    [{ "author" : "Your Name",
        "version": "Your Version",
        "name" : "Your Plugin Name",
        "url" : "Your Repositry Url",
        "rightbar" : [{
            "action" : "codiad.yourplugin.doSomething();",
            "icon" : "icon-info-circled",
            "title" : "This will be displayed in the rightbar"
            }],
        "contextmenu" : [{
            "action" : "codiad.yourplugin.doSomething();",
            "icon" : "icon-info-circled",
            "applies-to" : "both",
            "title" : "This will be displayed in the contextmenu"
            }]
        }]

A list of all icons can be found in style_guide.php of your installation. The rightbar section and the contextmenu section is optional and not required. 

**Javascript File**

    init.js
    
Loaded on startup, calls any other functions if required

    (function(global, $){

        var codiad = global.codiad;

        $(function() {
            codiad.yourplugin.init();
        });

        codiad.yourplugin = {

            init: function() {
            },

            doSomething: function() {
                alert('Hello World');
            }
        };
    })(this, jQuery);
    

**(Optional) CSS File**

    screen.css
    
Used for adding your custom style classes. Can be stored in your plugins folder or assigned to a theme.
