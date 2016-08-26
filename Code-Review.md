# Tic-Tac-Toe Grading Rubric

## HTML
- [X] proper DOCTYPE, html, head, and body tags
- [X] good indentation
- [X] each id is only used once
- [X] classes are applied on elements
- [X] links to CSS file, doesn't use `style` attribute
- [ ] links to JS file, doesn't embed JavaScript
```
// try to avoid using this, we haven't learned it yet 
<a href="javascript:startGame();">Restart</a>
```

## CSS
- [X] good indentation
- [X] sensible id, class names
- [X] no redundancy. Redundant styles are extracted as classes.

```
// Nice! A very simple CSS file.
```

## JavaScript
- [X] no syntax errors
- [X] good indentation
- [X] good variable names
- [X] minimal global variables
- [X] handles DOM loading without problems
- [X] functions have good scope (variables aren't declared outside functions)
- [X] functions use parameters
- [X] functions are used to reduce redundancy

## Gameplay Requirements
- [X] clicking on a box sets X or O
- [X] alternating clicks switches between X and O
- [X] X and O boxes display as different colors
- [X] a cell is not replayable after it's marked
- [X] a reset button clears the board (does not refresh the page)

## Overall Design
- [ ] one function handles click events for all boxes
- [X] gather user input from `<input>` tags, not `prompt()`
- [X] display messages in HTML, not using `alert()`

```
// although you only have one function to select your clicks 
// but you embedded the calls in the html page
// it would be nice to follow the addEventListener property and to it 
// that way earlier in the weeks. You could go for the other methods 
// further down the weeks. 
```

## Bonus
- [X] displays current turn
- [X] able to detect wins
- [X] win detection uses a helpful parameterized function
- [ ] includes a simple AI

```
Nice and short checkWinner() and checkRow() function! 
```

## Licensing
All content is licensed under a CC­BY­NC­SA 4.0 license.
All software code is licensed under GNU GPLv3. For commercial use or alternative licensing, please contact legal@ga.co.
