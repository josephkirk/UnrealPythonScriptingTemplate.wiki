Unreal provide ability to extend UE4 using `unreal.ToolMenus` class.

To extend ue4 editor you get the instance of ToolMenus through `unreal.ToolMenus.get()` then get the menu that get registered when UE4 Editor start up with `unreal.ToolMenus.get().find_menu(name_of_the_registered_menu)`

```python

# Get Toolbar

def get_toolbar():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar")

def get_staticmesh_toolbar():
    return unreal.ToolMenus.get().find_menu("AssetEditor.StaticMeshEditor.ToolBar")

def get_skeletalmesh_toolbar():
    return unreal.ToolMenus.get().find_menu("AssetEditor.SkeletalMeshEditor.ToolBar")

# Get Toolbar SubMenu

def get_buildcombo_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.BuildComboButton")

def get_buildcombo_ligtingquality_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.BuildComboButton.LightingQuality")

def get_buildcombo_ligtinginfo_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.BuildComboButton.LightingInfo")

def get_buildcombo_ligtingdensity_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.BuildComboButton.LightingInfo.LightingDensity")

def get_buildcombo_ligtingresolution_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.BuildComboButton.LightingInfo.LightingResolution")

def get_leveltoolbar_setttings_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.LevelToolbarQuickSettings")

def get_sourcecontrol_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.SourceControl")

def get_editormodes_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.EditorModes")

def get_openblueprint_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.OpenBlueprint")

def get_cinematics_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.Cinematics")

def get_compilecombo_sub_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.LevelEditorToolBar.CompileComboButton")

# Get Context Menu

def get_asset_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.AssetContextMenu")

def get_folder_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.FolderContextMenu")

def get_actor_context_menu():
    return unreal.ToolMenus.get().find_menu("LevelEditor.ActorContextMenu")

def get_dragdrop_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.DragDropContextMenu")

def get_sequence_asset_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.AssetContextMenu.LevelSequence")

def get_cameraanim_asset_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.AssetContextMenu.CameraAnim")

def get_mediaplayer_assetpicker_context_menu():
    return unreal.ToolMenus.get().find_menu("MediaPlayer.AssetPickerAssetContextMenu")

def get_soundwave_asset_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.AssetContextMenu.SoundWave")

def get_addnew_context_menu():
    return unreal.ToolMenus.get().find_menu("ContentBrowser.AddNewContextMenu")

def get_toolbar_item(name):
    return unreal.ToolMenus.get().find_menu(
        "LevelEditor.LevelEditorToolBar.{}".format(name)
    )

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