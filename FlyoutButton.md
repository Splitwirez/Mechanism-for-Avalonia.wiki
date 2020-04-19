The `FlyoutButton` is a simple control, comprised of a Button and a flyout which automatically opens when the Button is clicked.

![FlyoutButton](https://raw.githubusercontent.com/Splitwirez/Mechanism-for-Avalonia/master/ReadmeImages/FlyoutButton.png)

A word of warning: The `FlyoutButton` should never, under any circumstances, contain a multi-step process such as a wizard. Its contents should be simple, such as a list. More complex content should be placed in a less transient location.

### FlyoutContent and FlyoutContentTemplate
The `FlyoutContent` property is used to add content to the `FlyoutButton`'s flyout. The `FlyoutContentTemplate` property acts as a `ContentTemplate` property of sorts for the `FlyoutContent` property.

### FocusOnOpenElement
The `FocusOnOpenElement` property is used to transfer keyboard focus to an element within the flyout when the flyout is opened. If it is set or bound to an element, that element will receive focus when this occurs. Focus will be shifted back to the `FlyoutButton` itself automatically when the flyout is closed.

### AutoCloseFlyout
The `AutoCloseFlyout` property controls whether or not the flyout should close after an element within it is clicked.

### IsChecked
The `IsChecked` property also represents whether or not the flyout is open.

### Example
```xml
<mectrl:FlyoutButton xmlns:mectrl="clr-namespace:Mechanism.AvaloniaUI.Controls;assembly=Mechanism.AvaloniaUI" Name="FlyoutButton" Content="FlyoutButton" FocusOnOpenElement="{Binding ElementName=OkButton}">
	<mectrl:FlyoutButton.FlyoutContent>
		<StackPanel Orientation="Vertical" Margin="10" Spacing="10">
			<TextBlock Text="Flyout content" FontWeight="Bold"/>
			<TextBlock Text="You could also put a ListBox here or something, if needed." TextWrapping="Wrap"/>
			<ToggleButton Name="OkButton" IsChecked="{Binding !IsChecked, ElementName=FlyoutButton, Mode=TwoWay}">OK</ToggleButton>
		</StackPanel>
	</mectrl:FlyoutButton.FlyoutContent>
</mectrl:FlyoutButton>
```