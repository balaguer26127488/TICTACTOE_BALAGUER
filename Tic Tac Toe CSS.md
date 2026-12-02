# Tic Tac Toe CSS

Here is the CSS styling for the **Tic Tac Toe** game:

```css
body { 
font-family: 'Arial, Helvetica', sans-serif;
 text-align: center;
 background-color: rgb(103, 138, 253);
}
#status {
 font-size: 20px;
 font-weight: bold;
}

#board {
 display: grid;
 grid-template-columns: repeat(3, 100px);
 gap: 5px;
 justify-content: center;
 margin: 20px auto;
}

.cell {
 width: 100px;
 height: 100px;
 font-size: 40px;
 font-weight: bold;
 background-color: rgb(169, 207, 241);
 border: 2px solid black;
 cursor: pointer;

}

.cell:hover {
 background-color: rgb(228, 241, 255);
}

#restart {
 padding: 10px 20px 10px 20px;
 font-size: 16px;
 cursor: pointer;
}
```