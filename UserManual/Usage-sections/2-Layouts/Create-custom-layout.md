In order to create a custom layout, all you have to do is the following.  

**1**. Create a new class that represents your layout.
```javascript
export class MyLayout extends Monolith.Layout.BaseLayout {
    
    // This represents the array of items that are 
    // being added to the layout
    _items;
    
    constructor(){
        super(); // You need to call this
        
        // Perform the layout setup
    }
    
    addItem(component){
        // Add the given component to the array of items
    }
    
    renderView(){
        // Handles the rendering of the view and returns a DOMElement object
        // It should call the renderView() method of each item in the list
    }
}
```

**2**. Instantiate your class and use it
```javascript
// Import the class
import {MyLayout} from 'path/to/MyLayout.js';


// Create the layout instance
let myLayout = new MyLayout();

// Perform operations with the layout
```

