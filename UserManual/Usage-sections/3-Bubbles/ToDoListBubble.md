```javascript
// Create the ToDoListBubble
let toDoListBubble = new Monolith.Bubble.ToDoListBubble;

// --- GENERIC OPERATIONS ---

// Get the id of the bubble
let id = toDoListBubble.getId();

// Set the text associated with the bubble
toDoListBubble.setText("This bubble contains a lot of items that can be checked");

// Set the color of the text
toDoListBubble.setTextColor("#1A5418");

// Tell the bubble to format the text and so support the markdown notation
toDoListBubble.setFormatText(true);

// Disable text formatting
toDoListBubble.setFormatText(false);

// Set the highlight color for URLs
toDoListBubble.setUrlHighlightColor("#891C15");

// Set the bubble's text size in pixel
toDoListBubble.setTextSize(15);

// Set the message to show upon completion 
toDoListBubble.setCompletionMessage("The list has all been checked.")


// --- ITEMS OPERATIONS ---

// Add an item to the list
toDoListBubble.addItem("First item");

// You can specify a second parameter which tells if the item that is being added
// should be initially checked or not
toDoListBubble.addItem("Second item", true); 

// Set the text of an item
toDoListBubble.setItemText("New text", 0); // Changes the text of the first item

// Check an item
toDoListBubble.setChecked(true, 0); // Checks the first item

// Remove an item specifying the index of that item
toDoListBubble.removeItem(1); // Removes the "Second item" item, as indexes start from 0


// Tell the bubble to use selection marks when ticking the options
toDoListBubble.setUseSelectionMark(true);

// Set the character to use when ticking an option
toDoListBubble.setSelectionCharacter("X");

// Tell the bubble to color the check box when ticking the options
toDoListBubble.setUseSelectionMark(false);

// Set the color used to color the check box
toDoListBubble.setSelectionColor("#1D2565");

// Set the function to call when clicking an item
// This function will be called after the click of any of the items.
// The parameter indicates the view of the item that has been clicked
toDoListBubble.setOnItemClick(function(item){
    item.setText("New text after click");
});

// Set the function to call when long-clicking an item
// This function will be called after the long click of any of the items.
// The parameter indicates the view of the item that has been long clicked
toDoListBubble.setOnItemClick(function(item){
    item.setText("New text after long click");
});

```