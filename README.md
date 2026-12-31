## Usage

Slide deck shown in a browser as a full-screen book with turning pages.

## Structure

```
flipbook
├── index.html
├── images
│   └── slide<nn>.png
└── js
```

- **index.html** - the page. It lists every slide by name, so a new picture needs a line of its own there.
- **images** - one picture per slide, shown in the order `index.html` lists them.
- **js** - the page-turn library and jQuery, kept here so nothing loads from elsewhere.

## Controls

- **Next** - click, Right arrow, or tap the right third of the screen.
- **Previous** - right-click, Left arrow, or tap the left third.
- **Full screen** - the button at the top right, which shows when the mouse moves.

## Resources

- [turn.js](http://www.turnjs.com/)
