# API
Using the API is very easy. For quick work, there are two builder classes.

## Builders

### Solid Text
`SolidTextBuilder` builder class
* `text(String text)` - sets the text
* `color(AdvancedColor color | String hex)` - sets the color for the text
* `build()` - collects everything into a component

### Gradient Text
`GradientTextBuilder` builder class
* `text(String text)` - sets the text
* `addColor(AdvancedColor color | String hex)` - adds color to the gradient
* `blur(double blur)` - sets the blur for the gradient
* `build()` - collects everything into a component

## Component
`BaseChatComponent` base component class
* `renderComponent()` - returns TextComponent
* `[Deprecated] getJsonText()` - returns the constructed color string

From `BaseChatComponent` inherited `GradientTextBuilder` and `SolidTextBuilder`
