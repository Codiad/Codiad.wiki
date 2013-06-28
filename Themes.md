Themes are design extensions for Codiad to give your personal style to your users. 

## How do I add a new theme to Codiad

All themes are located in `themes`. Put your new theme in this folder and replace the default theme in your configuration with the foldername of your theme: https://github.com/Codiad/Codiad/blob/master/config.example.php#L20

## How to create a new theme for Codiad

Generally spoken, the easiest way is to copy the `default` folder and edit it to your needs. For public using of your theme, we would prefer to create a new repository on github containing all your changes. This repository should have at least one `readme.md` and `theme.json`. One example can be found at https://github.com/daeks/Codiad-Theme-Modern. 

As custom themes are not maintained by Codiad itself, we prefer to copy only components you want to modify as Codiad has a buildin functionallity to take the `default` components if your theme does not have them. Looking at the example above, that would mean that only the filemanager would be modified and the other components loaded from the `default` theme. 

**Meta Data File**

    theme.json

Theme file contains information about the theme, like name or author. It is formatted in JSON:

    [{ "author" : "Your Name",
        "version": "Your Version",
        "url" : "Your Repository URL"
        }]