The `CommandBar` is a context-sensitive container for various actions pertaining to app content.

![CommandBar in action](https://raw.githubusercontent.com/Splitwirez/Mechanism-for-Avalonia/master/ReadmeImages/CommandBar.gif)

### Alignment
The `CommandBar` has a property called `HorizontalItemsAlignment`, which controls the alignment of the controls which are currently visible in the main body of the `CommandBar`. Accepted values are `Left` and `Right`.

### End items
The `CommandBar` has another property called `EndItems`, which can be used to add a few extra controls to the right end of the `CommandBar`, which will always be visible regardless of its current size. This could be used for a variety of purposes, such as a Help button, or a View menu button. A corresponding `EndItemTemplate` is available if, for some reason, you decide to display data of some sort instead of commands here. This should only be done if the data in question will never exceed, say, 10 or so items (use discretion here as appropriate), otherwise you risk using up all the space in the `CommandBar` for this data and obstructing access to the main commands!

### Layers
`CommandBarLayer`s are used to control which elements in  the `CommandBar` should be shown. They have an `IsVisible` property, which can be set explicitly or controlled via `Binding`s. This property governs the visibility of the elements within the `CommandBar` - if any of the layers referenced in an element's `VisibleOnLayers` property have `IsVisible="true"`, the element will be shown. Otherwise, it will be hidden, unless its `VisibleOnLayers` property is not set at all.


### Example
```xml
    <mecb:CommandBar
    xmlns:mecb="clr-namespace:Mechanism.AvaloniaUI.Controls.CommandBar;assembly=Mechanism.AvaloniaUI"
    xmlns:mecore="clr-namespace:Mechanism.AvaloniaUI.Core;assembly=Mechanism.AvaloniaUI">
      <mecb:CommandBar.Layers>
        <mecb:CommandBarLayer x:Name="Layer1" Identifier="LayerOne"/>
        <mecb:CommandBarLayer x:Name="Layer2" Identifier="LayerTwo"/>
      </mecb:CommandBar.Layers>
      <Button Content="Always visible">
        <mecore:AttachedIcon.Icon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.Icon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerOne,LayerTwo" Content="Visible on all layers">
        <mecore:AttachedIcon.Icon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.Icon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerOne" Content="Visible on LayerOne only">
        <mecore:AttachedIcon.Icon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.Icon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerTwo" Content="Visible on LayerTwo only">
        <mecore:AttachedIcon.Icon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.Icon>
      </Button>
      <mecb:CommandBar.EndItems>
        <Button>
          <Panel Width="16" Height="16">
            <Ellipse Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
            <TextBlock Text="?" FontWeight="Bold" HorizontalAlignment="Center" TextAlignment="Center" Foreground="{Binding $parent[Button].Foreground}"/>
          </Panel>
        </Button>
      </mecb:CommandBar.EndItems>
    </mecb:CommandBar>
```