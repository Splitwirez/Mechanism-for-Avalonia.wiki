The `FlyoutButton` is a simple control, comprised of a Button and a flyout which automatically opens when the Button is clicked.

![FlyoutButton](https://raw.githubusercontent.com/Splitwirez/Mechanism-for-Avalonia/master/ReadmeImages/FlyoutButton.png)

### FlyoutContent and FlyoutContentTemplate
The `FlyoutContent` property is used to add content to the `FlyoutButton`'s flyout. The `FlyoutContentTemplate` property acts as a `ContentTemplate` property of sorts for the `FlyoutContent` property.

### FocusOnOpenElement
The `FocusOnOpenElement` property is used to transfer keyboard focus to an element within the flyout when the flyout is opened. If it is set or bound to an element, that element will receive focus when this occurs. Focus will be shifted back to the `FlyoutButton` itself automatically when the flyout is closed.

### IsChecked
The `IsChecked` property also represents whether or not the flyout is open.