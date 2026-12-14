# Carbon Date This Drink

A guessing game built from 133 vintage cocktail books printed between 1862 and 1951.

You read a recipe exactly as one book printed it and say which era that printing is from. The measures, the bottles and the sweeteners give it away. Below the game:

- **The Ledger**: how often each ingredient turns up, decade by decade.
- **The Back Bar**: which bottles the most titles call for by name, with a short history of each.
- **One for the Road**: toasts and one-liners quoted from the books.

## How it was made

The source is a private collection of scanned bar books. Their text was machine-read and parsed into about 32,000 printed recipes, then grouped by drink, ingredient and brand. The numbers are approximate: this is a machine pass, not a hand-checked index.

The 40 game rounds were written by hand from the page text. Brand histories come from each brand's Wikipedia entry, read December 2026.

## Files

- `index.html`: the whole page, styles and script included
- `paper.jpg`: the background sheet

No build step. Open `index.html` or serve the folder.

Built by [Kyle Ford](https://bykyleford.com).
