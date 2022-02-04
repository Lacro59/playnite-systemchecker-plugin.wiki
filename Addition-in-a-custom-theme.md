You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **SystemChecker**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                   |
| ------------------------------ | ---------------------- | ------------- | ------------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Parameters to display or not the plugin button.               | 
| EnableIntegrationButtonDetails | bool                   | false         | Parameters to display or not more infos in the plugin button. | 
| EnableIntegrationViewItem      | bool                   | false         | Parameters to display or not a simple item games list.        | 

### Plugin data for game selected

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| HasData                        | bool                   | false         | Indicates if the game has data.                             |
| IsMinimumOK                    | bool                   | false         | Indicates if the game has minimum requirements.             |
| IsRecommandedOK                | bool                   | false         | Indicates if the game has recommanded requirements.         |
| IsAllOK                        | bool                   | false         | Indicates if the game has all requirements.                 |
| RecommandedStorage             | string                 | string.empty  | Formatted storage recommanded                               |

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### ViewItem (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SystemChecker_PluginViewItem" />
```

### Button (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SystemChecker_PluginButton" />
```
![](https://i.imgur.com/0f8SUau.png)

## Custom elements with plugin data

### Button (example)
```
<Button Name="PART_CustomSysCheckerButton">
    <ContentControl x:Name="SystemChecker_PluginViewItem" />
</Button>
```