In order to create a new bubble type you have to do as follows.

**1**. Create a new class which extends from `Monolith.Bubble.BaseBubble`.
```javascript
export class CustomBubble extends Monolith.Bubble.BaseBubble {
    
    constructor(params){
        super(); // Always remember to call super!
        
        // Do something with the params
        // Setup the bubble
    }
    
    customOperation(){
        // Perform a custom operation
    }
    
    renderView(){
        super.renderView(); // Again, necessary call
        
        // Return a DOMElement object
    }
    
}
```

**2**. Put the following code wherever you want. Thi can be done even inside the same file that contains the class
definition, outside the definition itself.
```javascript
Monolith.Bubble.addBubble("key", function(message){
    // Create the bubble
    let customBubble = new CustomBubble(params);
    
    // Perform the operations you want
    customBubble.customOperation();
    
    // Return the setup bubble
    return customBubble;
});
```
Please note that this function takes two parameters:
1. A `string` which defines the unique key that identifies your custom bubble.  
   A good naming conventions for this key would be using the [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation)
   (e.g. `com.mycompany.bubble.custom`) which allows you to identify your custom bubble type among all the other bubbles 
   types.
2. A `function` which takes as parameter a `message` object that identifies a 
   [Rocket.chat message](https://rocket.chat/docs/developer-guides/realtime-api/the-message-object/).  
   This function is the one that creates the bubble, taking data from the parameter object, performs operation on
   it if there's the need, and then return it.
   
##### Note
All of the written above should be made **only** inside the `client` directory of your Meteor project, otherwise it will
make your application crash.