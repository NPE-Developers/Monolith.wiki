```javascript
// Create a TextWidget
let textWidget = new Monolith.Widget.TextWidget();

// Set the text. Markdown notation is also supported
textWidget.setText("Foo");
textWidget.setText("[Markdown](https://en.wikipedia.org/wiki/Markdown) __is supported__ **too**")

// Set the text color using HEX notation (http://www.color-hex.com/)
textWidget.setTextColor("#C61A10");

// Set the text size in pixel
textWidget.setTextSize(15);

// Set the URL highlighting color
textWidget.setUrlHighligthColor("#EE42F4");

// Enable or disable the text formatting, this includes also URL highlighting
textWidget.setFormatText(true);
textWidget.setFormatText(false);
```