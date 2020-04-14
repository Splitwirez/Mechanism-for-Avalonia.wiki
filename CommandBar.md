The `CommandBar` is a context-sensitive container for various actions pertaining to app content.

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
        <mecore:AttachedIcon.AttachedIcon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.AttachedIcon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerOne,LayerTwo" Content="Visible on all layers">
        <mecore:AttachedIcon.AttachedIcon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.AttachedIcon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerOne" Content="Visible on LayerOne only">
        <mecore:AttachedIcon.AttachedIcon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.AttachedIcon>
      </Button>
      <Button mecb:CommandBar.VisibleOnLayers="LayerTwo" Content="Visible on LayerTwo only">
        <mecore:AttachedIcon.AttachedIcon>
          <Path Data="M 0 8 L 16 0 L 16 16 Z" Width="16" Height="16" Fill="{DynamicResource ThemeBackgroundBrush}" Stroke="{DynamicResource ThemeBorderMidBrush}" StrokeThickness="1"/>
        </mecore:AttachedIcon.AttachedIcon>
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