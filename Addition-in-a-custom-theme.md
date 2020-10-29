# Differents resources disponible with DynamicResource
| Name                       | Type                   | Default       | Description                       |
| -------------------------- | ---------------------- | ------------- | --------------------------------- |
| Scheck_HasData             | bool                   | false         | if have data                      |
| Scheck_IsMinimumOK         | bool                   | false         | if pc has minimin requirement     |
| Scheck_IsRecommandedOK     | bool                   | false         | if pc has recommanded requirement |
| Scheck_IsAllOK             | bool                   | false         | if pc has all requirement         |

# Code integration example with options "Custom theme integration"

## Show a element if there is data
```
<StackPanel Tag="{DynamicResource Scheck_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if the plugin is actived
```
<StackPanel Tag="{DynamicResource Scheck_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if there is data and the plugin is actived
```
<StackPanel Tag="{DynamicResource Scheck_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a button that open plugin view
```
<StackPanel Name="PART_ScheckButtonWithJustIcon" With="optional" Height="optional" />
```
![](https://i.imgur.com/aH8T3Ia.png)

##Show a button advanced that open plugin view
```
<StackPanel Name="PART_ScheckButtonWithJustIconAndDetails" With="optional" Height="optional" />
```
![](https://i.imgur.com/9ixBfQS.png)

## Create a custom button what open plugin view
```
<Button Name="PART_ScheckCustomButton">your custom template here</Button>
```