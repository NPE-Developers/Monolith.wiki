```javascript
// Create a new HorizontalLayout
let horizontalLayout = new Monolith.Layout.HorizontalLayout();

// Add a widget to the right of the layout
horizontalLayout.addComponent(myWidget);

// Add another layout inside the layout
horizontalLayout.addComponent(myLayout);

// Render the layout view with all of its contents
let domElement = horizontalLayout.renderView();
// Perform operations with the returned DOMElement
```