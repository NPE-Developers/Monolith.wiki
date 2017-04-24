```javascript
// Create a new CheckListItemWidget
let checkListItemWidget = new Monolith.Widget.CheckListItemWidget;

// Set the text associated with the item
checkListItemWidget.setText("Click me!");

// Customize the check appereance
checkListItemWidget.setUseSelectionMark(true); // Color the check box instead of using a check tick
checkListItemWidget.setSelectionColor("#AAAAAA"); // Set the color that will be used to color the check box
checkListItemWidget.setUseSelectionMark(false); // Use a check tick
checkListItemWidget.setSelectionCharacter("X"); // Set the character used as check tick

// Check or un-check the option
checkListItemWidget.setChecked(true); // Checked
checkListItemWidget.setChecked(false); // Un-checked

// Know it the option is checked or not
let isChecked = checkListItemWidget.isChecked();
if (isChecked){
    // The option is checked
} else {
    // The option is not checked
}


// Set the action to perform on click
checkListItemWidget.setOnClick(function(item){
    // The item parameter represents the view of the item that has been clicked
    item.setText("New text after click");
});

// Set the action to perform after a long click (1000 ms)
checkListItemWidget.setOnLongClick(function(){
    // The item parameter represents the view of the item that has been clicked
   item.setText("New text after long click");
});


// Delete the item
checkListItemWidget.removeOption();
```