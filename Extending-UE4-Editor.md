Unreal provide ability to extend UE4 using `unreal.ToolMenus` class.

To extend ue4 editor you get the instance of ToolMenus through `unreal.ToolMenus.get()` then get the menu that get registered when UE4 Editor start up with `unreal.ToolMenus.get().find_menu(name_of_the_registered_menu)`. This function will return `unreal.ToolMenu` that can be used to add new menu and button.

[Add new menu and sub menu](Extending-editor/Add-new-menu-and-sub-menu)