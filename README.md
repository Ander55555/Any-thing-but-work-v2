# Anything But Work

A browser game library with a dark, glassy design. It lists about 660 web games, and each one opens from a single page.

## Files

| File | What it does |
|---|---|
| `index.html` | The library page: layout, styling and search |
| `games.js` | The game list. Each entry has a `name` and a `url` |

## Add a game

Add a line to the `games` array in `games.js`:

```js
{ name: "My Game", url: "https://example.com/my-game.html" },
```

## Run it

Open `index.html` in a browser, or host the folder on GitHub Pages.
