# Tic Tac Toe HTML Source

Below is the HTML markup for the **Tic Tac Toe** web page (`index (1).html`), including references to the external stylesheet (`style.css`) and script (`script.js`).

```html
<!DOCTYPE html>
<html lang="en">
 <head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>Tic Tac Toe</title>
 <!-- INTERNAL (EMBEDDED) CSS -->
 <link rel="stylesheet" href="style.css">
 </head>

 <body>
 <h1>TIK TAC TOE</h1>
 <!-- INLINE CSS -->
 <p id="status">Player X's turn</p>

 <div id="board">
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 <button class="cell"></button>
 </div>

 <button id="restart">Restart</button>

 <script src="script.js"></script>

 </body>
</html>
```

## Key Elements

- **Heading (`<h1>`)**: Displays the game title (`TIK TAC TOE`).
- **Status (`<p id="status">`)**: Shows whose turn it currently is (`Player X's turn`).
- **Game Board (`<div id="board">`)**: Contains 9 `<button class="cell">` elements representing the grid spaces.
- **Restart Control (`<button id="restart">`)**: Button for restarting the game.
- **Linked Assets**: Connects `style.css` in the `<head>` and `script.js` at the end of `<body>`.