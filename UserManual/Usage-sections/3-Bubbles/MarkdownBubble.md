```javascript
// Create the bubble
let markdownBubble = new Monolith.Bubble.MarkdownBubble("Optional text here");

// Change the bubble text
markdownBubble.setText("Text with **markdown** __inside__");

// Render the bubble
markdownBubble.renderView();


Monolith.Bubble.addBubble('bubbleType', function(message){
    // Ritorna bolla costruita
    
    bubble = new Monolith.Bubble.MiaBolla(miotest);
});
```


Monolith.Bubble.addBubble('bubbleType', function(message)(){)