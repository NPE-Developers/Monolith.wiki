### Layouts
#### Using a layout
##### HorizontalLayout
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


##### VerticalLayout
```javascript
// Create a new VerticalLayout
let verticalLayout = new Monolith.Layout.VerticalLayout();

// Add a widget to the bottom of the layout
verticalLayout.addComponent(myWidget);

// Add another layout inside the layout
verticalLayout.addComponent(myLayout);

// Render the layout view with all of its contents
let domElement = verticalLayout.renderView();
// Perform operations with the returned DOMElement
```

#### Creating a custom layout
In order to create a custom layout, all you habe to 