To extend menu first you need to query relevant `ToolMenu` object to extend

This show method on on how to get common menu point to extend. Depend on project there might be custom menu from custom build or plugin that can also be extend with the same method.

![Common Menus To Extend](resources/extending-editor/common-menus.png "Common Main Menu To Extend")

```python
# Get Main Menu

def get_mainmenu():
    return unreal.ToolMenus.get().find_menu("MainFrame.MainMenu")

def get_file_menu():
    return unreal.ToolMenus.get().find_menu("MainFrame.MainMenu.File")

def get_edit_menu():
    return unreal.ToolMenus.get().find_menu("MainFrame.MainMenu.Edit")

def get_asset_menu():
    return unreal.ToolMenus.get().find_menu("MainFrame.MainMenu.Window")

def get_window_menu():
    return unreal.ToolMenus.get().find_menu("MainFrame.MainMenu.Help")
```

