In order to create a new custom widget and add it to Monolith so than you can use it like the default ones, you have todo 
as follows.

**1**. Create a new class which extends from `BaseWidget`
```javascript
export class MyWidget extends Monolith.Widget.BaseWidget {

    constructor(){
        this.super(); // You need to call this to create the above hierarchy
        
        // Initialize your widget here
    }
    
    renderView(){
        // Renders the view of the widget and returns a DOMElement object
    }

    performOperation(){
        // Perform some operation
    }

}
```

**2**. Use your widget wherever you want
```javascript
// Import the widget
import {MyWidget} from '/path/to/MyWidget.js';

// Istantiate the widget
let myWidget = new MyWidget();

// Perform operations with the widget
myWidget.performOperation();

// Render the widget's view
myWidget.renderView();
```

###### Note
The default widget's behaviour does **not** let the user use a single widget without a bubble container that holds it.
If you plan to render the widget's view inside a Rocket.chat room, please create a bubble and add your widget to the 
bubble, so that the bubble will render it and show it to the user.