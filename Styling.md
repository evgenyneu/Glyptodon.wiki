<img src='https://raw.githubusercontent.com/exchangegroup/Glyptodon/master/Graphics/Drawings/Glyptodon_Riha2000.jpg' alt='UI widget for displaying 'no results' message in iOS' width='450'>

*Drawing of a Glyptodon by Pavel Riha. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Glyptodon_(Riha2000).jpg).*


### Styling a single message view

One can style a given view by using its `glyptodon.style` property. The styles are set before the view is shown.

```Swift
view.glyptodon.style.view.backgroundColor = UIColor.whiteColor()
```

### Default styles for all message views

Instead of setting the styles for each individual view one can also change default styles for all message views in the app:

```Swift
GlyptodonButtonDefaultStyles.color = GlyptodonColor.fromHexString("#7CB06F")
GlyptodonViewDefaultStyles.backgroundColor = UIColor.whiteColor()
GlyptodonTitleDefaultStyles.color = UIColor.blackColor()
```

**Note**: The corresponding property of the view style must be `nil` in order for default styles to be applied.


## View styles

View styles describe the appearance and behaviour of the whole message view. One can use `style.view` property for styling the message view. For example:

```Swift
view.glyptodon.style.view.backgroundColor = UIColor.whiteColor()
```

List of available bar styles:

* **animationDurationSeconds**: Duration of the fade animation that is used to show or hide the message view. Setting it to 0 will result in no animation. Default: `0.3`.
* **backgroundColor**: Background color of the message view. Default: `#EEEEEE`.


## Title styles

Use `style.title` property for styling the title label. For example:

```Swift
view.glyptodon.style.title.color = GlyptodonColor.fromHexString("#455840")
```

List of available bar styles:

* **color**: Color of the title text. Default: `#666666`.
* **font**: Font of the title text. Default: dynamic type `UIFontTextStyleTitle1`.
* **horizontalMargin**: Horizontal margin between the title and the edge of the view. Default: `15`.
* **numberOfLines**: The maximum number of lines in the title. Default: `5`.
* **shadowColor**: Color of text shadow. Default: `nil`.
* **shadowOffset**: Text shadow offset. Default: `nil`.
* **verticalOffset**: Vertical offset of the title relative to the center of the view. If zero the label is aligned exactly at the vertical centre. Default: `0`.


## Button styles

Use `style.button` property for styling the button. For example:

```Swift
view.glyptodon.style.button.font = UIFont.preferredFontForTextStyle(UIFontTextStyleBody)
```

List of available bar styles:

* **color**: Color of the button title. Default: `#007AFF`.
* **colorHighlighted**: Color of the button title when it's tapped. Default: `#007AFF33`.
* **font**: Font of the button title. Default: dynamic type `UIFontTextStyleBody`.
* **horizontalMargin**: Horizontal margin between the button and the edge of the view. Default: `15`.
* **numberOfLines**: The maximum number of lines in the button title. Default: `5`.
* **shadowColor**: Color of text shadow. Default: `nil`.
* **shadowOffset**: Text shadow offset. Default: `nil`.
* **verticalMargin**: Vertical margin between the title and the button. Default: `20`.